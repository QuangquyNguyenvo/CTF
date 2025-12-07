# WannaGame Championship 2025

| Category | Challenge |
|---|---|
| Cryptography | King Halo |

## Giới thiệu

Chào anh em, nay mình chia sẻ lại quá trình giải bài **King Halo**. Đây là một bài khá hay ho trong giải WannaGame vừa rồi, kết hợp giữa Cryptography và một chút Logic game. Là một người chơi game "gái ngựa" (Uma Musume) gần cả trăm giờ chơi thì mình cảm thấy khá hứng thú với tiêu đề của bài này nên mình đã cố giải cho xong mặc dù nó tốn cũng kha khá thời gian.

## Mở đầu

Ban đầu đề cho chúng ta 1 file nén `attachments.tar` và một đường link instance để kết nối đến server.

Giải nén file ra thì bên trong là toàn bộ source code của server (được viết bằng Rust). Dạo qua một vòng thì thấy có đủ các file xử lý logic game, tính toán Merkle Tree... bla bla bla.

Kết nối thử vào server thì game bắt mình đặt tên ngựa, chọn chiến thuật và tham gia đua. Luật chơi nghe thì đơn giản nhưng cực khoai: Bạn phải **thắng liên tiếp 50 vòng**. 
Nghe qua thì thấy hơi gacha giống game con ngựa, nhưng thực ra chủ yếu là mình sẽ tìm bug. Chỉ cần thua 1 ván là cook luôn, phải chơi lại từ đầu.

Sau khi đọc code và nghiên cứu một hồi, mình phát hiện ra 2 vấn đề tồn tại trong source code giúp mình có thể hack trò này.

### 1. Merkle Tree

Dành cho ai chưa biết thì Merkle Tree thường dùng để kiểm tra tính toàn vẹn của dữ liệu. Trong bài này, Server gom thông tin 16 con ngựa lại thành một cái cây, mỗi con ngựa là một cái lá (Leaf). Để chứng minh mình sở hữu con ngựa nào, mình phải đưa ra bằng chứng (Proof) tương ứng.

Tuy nhiên, đoạn code xác thực Proof trong file `src/server.rs` lại có vấn đề:

```rust
// Dòng 268 trong src/server.rs
// Hàm verify_proof(root, leaf, proof, expected_depth)
if !verify_proof(root, provided_leaf, &provided_proof, provided_proof.len()) {
    writeln!(writer, "Invalid proof. Game over.")?;
    return Ok(());
}
```

Các bạn nhìn kỹ tham số cuối cùng: `provided_proof.len()`.

Hàm `verify_proof` cần biết độ sâu của cây để kiểm tra. Đáng lẽ server phải dùng một số cố định (ví dụ cây 4 tầng), nhưng dev lại lấy luôn **độ dài proof do mình gửi lên**.

Điều này dẫn đến một lỗ hổng nghiêm trọng: **Nếu mình gửi Proof rỗng `[]` thì sao?**
- Server thấy độ dài = 0, nó hiểu là cây này có độ sâu 0.
- Với độ sâu 0, logic kiểm tra cực kỳ đơn giản: Nó chỉ so sánh `Leaf == Root`.
- Vòng lặp kiểm tra index cũng bị bỏ qua vì proof rỗng không có gì để lặp.

**Kết luận**: Chỉ cần gửi `proof: []` và set `leaf = root`, mình có thể nhận vơ bất kỳ con ngựa nào (Index nào cũng được) mà server vẫn chấp nhận là hợp lệ.

### 2. Dự đoán kết quả

Bypass được vụ kiểm tra rồi, nhưng vẫn phải chọn đúng con ngựa **SẼ VỀ NHẤT**. Chọn sai ngựa thì vẫn thua như thường.

Mò vào file `src/racing.rs` thì thấy cơ chế đua ngựa dựa hoàn toàn vào chỉ số (Stats) và Random.
- Stats thì server đã công khai hết cho mình ở đầu mỗi vòng (Speed, Stamina, Power...).
- Random thì được seed mỗi vòng. Mặc dù không biết seed, nhưng mình có thể dùng phương pháp chạy thử thật nhiều lần để tìm ra lựa chọn tối ưu.

**Ý tưởng**:
Vì đã có sẵn code Rust của server nên ta chi cần dựa vào file này để viết tool thôi không cần phải đoán mò hay viết lại một file Python mới vừa tốn công vừa dễ sai.

-> Mình chỉ cần copy luôn file `racing.rs` ra, build thành một 1 cái tool riêng. Mỗi vòng đua, mình sẽ ném chỉ số 16 con ngựa vào tool đó cho nó chạy thử tầm 2000 lần. Con nào có tỉ lệ thắng cao nhất thì khả năng cao con đó pass được 50 vòng win liên tục, mình sẽ chọn con ngựa này để đem đi đua.

---

## Cách tiếp cận

### Bước 1: viết Tool dự đoán

Mình tạo một file binary Rust mới (`src/bin/predictor.rs`) sử dụng y nguyên logic của `racing.rs` nhưng thêm phần chạy lặp (loop) để thống kê kết quả.

Dưới đây là đoạn code chính của file `predictor.rs`:

```rust
use std::io::{self, Read};
use serde::Deserialize;
use std::collections::HashMap;

// Import module racing.rs gốc của server để đảm bảo logic 100% giống nhau
#[path = "../racing.rs"]
mod racing;
use racing::{simulate_race, RaceEntry, Strategy};

#[derive(Deserialize)]
struct InputData {
    distance: f64,
    horses: Vec<HorseInput>,
}

// ... (Struct HorseInput để map dữ liệu JSON) ...

fn main() {
    // 1. Đọc dữ liệu các con ngựa (JSON) từ Python gửi sang
    let mut buffer = String::new();
    io::stdin().read_to_string(&mut buffer).unwrap();
    let input: InputData = serde_json::from_str(&buffer).expect("Failed to parse JSON");

    // 2. Chuyển đổi sang format của game
    let entries: Vec<RaceEntry> = input.horses.iter().map(|h| {
        // ... mapping stats ...
    }).collect();

    let mut win_counts = HashMap::new();
    
    // 3. Chạy giả lập 2000 lần với seed khác nhau + Mỗi lần chạy sẽ dùng một seed ngẫu nhiên (i)
    for i in 0..2000 {
        let results = simulate_race(&entries, input.distance, i as u64);
        
        // Lấy con về nhất (index 0 trong mảng kết quả)
        if let Some(winner) = results.first() {
            *win_counts.entry(winner.index).or_insert(0) += 1;
        }
    }

    // 4. Tìm ra con ngựa có số lần thắng nhiều nhất
    let (best_index, _) = win_counts.iter().max_by_key(|entry| entry.1).unwrap();
    
    // In ra kết quả để Python đọc
    println!("{}", best_index);
}
```

Sau đó compile ra file chạy:
`cargo build --release --bin predictor`

### Bước 2: Viết Script Auto bằng Python

Script này sẽ tự động hóa mấy cái quy trình như: kết nối, parse dữ liệu, gọi tool dự đoán và gửi payload.

```python
#!/usr/bin/env python3
"""
King Halo CTF Exploit - Rust Prediction
Tự động hóa việc giải challenge King Halo bằng cách sử dụng binary Rust để mô phỏng
kết quả đua và khai thác lỗ hổng xác thực Merkle Tree.
"""

import socket
import json
import re
import time
import subprocess
import os
import sys

# Cấu hình Server
HOST = "challenge.cnsc.com.vn"
PORT = 31074
# Xác định đường dẫn file Rust đã compile (nằm trong thư mục target/release)
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
PREDICTOR_PATH = os.path.join(BASE_DIR, "target", "release", "predictor.exe")

if not os.path.exists(PREDICTOR_PATH):
    # Fallback cho trường hợp chạy trên Linux/Mac không có đuôi .exe
    PREDICTOR_PATH = os.path.join(BASE_DIR, "target", "release", "predictor")

def recv_until(sock, delimiter, timeout=15):
    """Nhận dữ liệu từ socket cho đến khi gặp chuỗi delimiter"""
    data = b""
    sock.settimeout(timeout)
    try:
        while delimiter not in data:
            chunk = sock.recv(4096)
            if not chunk:
                break
            data += chunk
    except socket.timeout:
        pass
    return data

def parse_horses(data: str):
    """Phân tích dữ liệu text từ server để lấy thông tin các con ngựa"""
    # Lấy độ dài đường đua
    dist_match = re.search(r"Race distance: (\d+)m", data)
    distance = int(dist_match.group(1)) if dist_match else 2000
    horses = []
    # Regex để parse bảng thông tin ngựa
    # Format: Index | Name | Strategy | [Speed Stamina Power Guts Wit]
    pattern = r"[\*\s](\d+)\s+\|\s+(.+?)\s+\|\s+(.+?)\s+\|\s+\[\s*([\d.]+)\s+([\d.]+)\s+([\d.]+)\s+([\d.]+)\s+([\d.]+)\s*\]"
    
    for match in re.finditer(pattern, data):
        idx = int(match.group(1))
        name = match.group(2).strip()
        strategy = match.group(3).strip()
        speed = float(match.group(4))
        stamina = float(match.group(5))
        power = float(match.group(6))
        guts = float(match.group(7))
        wit = float(match.group(8))
        
        horses.append({
            'index': idx,
            'name': name,
            'strategy': strategy,
            'speed': speed,
            'stamina': stamina,
            'power': power,
            'guts': guts,
            'wit': wit
        })
    
    if len(horses) != 16:
        print(f"Warning: Chỉ parse được {len(horses)} con ngựa (yêu cầu 16).")
        
    return distance, horses

def predict_winner_rust(distance, horses):
    """Gọi file Rust mô phỏng đua và trả về con thắng"""
    input_data = {
        "distance": float(distance),
        "horses": horses
    }
    try:
        proc = subprocess.Popen(
            [PREDICTOR_PATH],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True
        )
        # Gửi JSON dữ liệu ngựa
        stdout, stderr = proc.communicate(input=json.dumps(input_data))
        if proc.returncode != 0:
            print(f"Lỗi từ Predictor Rust: {stderr}")
            return None, 0.0
        # Rust trả về format: "INDEX WIN_RATE"
        parts = stdout.strip().split()
        if len(parts) >= 2:
            return int(parts[0]), float(parts[1])
        elif len(parts) == 1:
             return int(parts[0]), 0.0
        return None, 0.0
    except Exception as e:
        print(f"Không thể chạy predictor: {e}")
        print(f"Đảm bảo file tồn tại tại: {PREDICTOR_PATH}")
        return None, 0.0

def run_exploit():
    print("=== King Halo Solver: Rust Simulation Strategy ===")
    print(f"Target: {HOST}:{PORT}")
    print(f"Predictor tool: {PREDICTOR_PATH}")
    
    while True: # Vòng lặp retry nếu thua
        try:
            print("\nĐang kết nối...")
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            sock.connect((HOST, PORT))
            
            # Mấy cái thông tin ban đầu
            recv_until(sock, b"Good luck!\n", timeout=10)
            recv_until(sock, b"horse name: ", timeout=10)

            wins = 0
            # Vòng lặp 50 màn chơi
            for round_num in range(1, 51):
                # 1. mấy cái tên với chiến thuật bla bla bla (chọn 3 vì nó ổn định)
                sock.sendall(b"Anh_o_i_i\n")
                recv_until(sock, b"Strategy selection: ")
                sock.sendall(b"3\n") 
                
                # 2. Nhận dữ liệu trận đấu
                # Dữ liệu Merkle Root
                data_bytes = recv_until(sock, b"Submit your proof JSON:")
                data = data_bytes.decode(errors='ignore')
                root_match = re.search(r"Merkle root: ([a-f0-9]+)", data)
                if not root_match:
                    print(f"[R{round_num}] Lỗi: Không tìm thấy Merkle root.")
                    break
                root = root_match.group(1)
                
                # Lấy thông tin 16 con ngựa
                distance, horses = parse_horses(data)
                
                # 3. SÁU

                # 4. DỰ ĐOÁN
                pred_idx, win_rate = predict_winner_rust(distance, horses)
                
                if pred_idx is None:
                    print(f"[R{round_num}] Dự đoán thất bại. Retrying...")
                    break
                
                # 5. GỬI PAYLOAD 
                payload = {
                    "index": pred_idx,          # Index con ngựa mình dự đoán sẽ thắng
                    "leaf": root,               # Gán Leaf bằng chính Root
                    "path_elements": [],        # Proof rỗng
                    "path_indices": []
                }
                sock.sendall((json.dumps(payload) + "\n").encode())
                
                # 6. Kiểm tra kết quả vòng đấu
                response = ""
                while True:
                    try:
                        chunk = sock.recv(4096).decode(errors='ignore')
                        if not chunk: break
                        response += chunk
                        
                        # Trường hợp thắng vòng này -> Server hỏi tên cho vòng sau
                        if "horse name: " in response:
                            wins += 1
                            print(f"[R{round_num}] WIN! Streak: {wins}/50 (Dự đoán: #{pred_idx} - WR: {win_rate*100:.1f}%)")
                            break
                            
                        # Trường hợp thắng cả game (Flag)
                        if "flag" in response.lower() or "Congrats" in response:
                            print("\n" + "#"*60)
                            print("FLAG CAPTURED!!!")
                            print("#"*60)
                            print(response)
                            return # Kết thúc chương trình
                            
                        # Trường hợp thua
                        if "lost the race" in response:
                            winner_match = re.search(r"Winner: (.+?) \(", response)
                            actual_winner = winner_match.group(1) if winner_match else "Unknown"
                            print(f"[R{round_num}] THUA. Dự đoán #{pred_idx}. Người thắng thật: {actual_winner}")
                            break
                            
                        # Trường hợp lỗi game/proof
                        if "Game over" in response or "Invalid" in response:
                            print(f"[R{round_num}] Game Error: {response}")
                            break
                            
                    except socket.timeout:
                        print("Timeout waiting for response")
                        break
                
                # Thoát vòng lặp for nếu thua để ra vòng while chơi lại từ đầu
                if "lost the race" in response or "Game over" in response or "Invalid" in response:
                    break
            
            sock.close()
            time.sleep(1)
            
        except KeyboardInterrupt:
            print("\nStopped by user.")
            break
        except Exception as e:
            print(f"Connection error: {e}")
            time.sleep(2)

if __name__ == "__main__":
    run_exploit()
```

---

## Kết quả

Chạy script và cầu nguyện nó sẽ win 50 ván liên tiếp, nếu nó thua thì script sẽ tự động bắt đầu lại từ đầu cho tới khi nào mình đủ rùa chó và win được.

```text
=== King Halo Solver ===
Connecting...
[Vòng 1] WIN! Streak: 1/50 (Tỉ lệ thắng: 100.0%)
[Vòng 2] WIN! Streak: 2/50 (Tỉ lệ thắng: 100.0%)
...
[Vòng 15] WIN! Streak: 15/50 (Tỉ lệ thắng: 100.0%)
[Vòng 36] WIN! Streak: 36/50 (Tỉ lệ thắng: 93.6%)
...
[Vòng 49] WIN! Streak: 49/50 (Tỉ lệ thắng: 97.2%)
[Vòng 50] WIN! Streak: 50/50 (Tỉ lệ thắng: 100.0%)

FLAG CAPTURED!!!
```

Flag thu được sau khi win: `W1{l-fORG07_t0-cH3Ck-P4th_L3Ng7h_OF_tH3_m3RKl3_Tr33709cb}`

Bài học rút ra là: Nhớ chơi game con ngựa nhiều vào để có khả lăng giải được mấy bài tương tự như lày ;3.
