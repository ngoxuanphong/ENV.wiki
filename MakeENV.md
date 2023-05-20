# TỔNG HỢP HƯỚNG DẪN CODE HỆ THỐNG
Link git hệ thống mẫu: [Mẫu](https://github.com/ngoxuanphong/ENV/tree/main/Base/Splendor_v2)
## 1. Thiết kế mô phỏng environment, actions và state
### 1. Environment (env)
* Chứa thông tin về tất cả các yếu tố có trong game. Có thể hiểu env giống như góc nhìn
của người quản trò (trọng tài) đứng ngoài quan sát, có thể thấy được trạng thái của bàn
chơi và trạng thái của toàn bộ người chơi.
* Mô phỏng env dưới dạng một hoặc nhiều array để phù hợp với việc sử dụng thư viện
“python numba” tối ưu thời gian chạy.
* Thiết kế env như nào?
Tìm hiểu và quan sát những người khác chơi game để bước đầu xác định các thông tin
cần phải mô phỏng trong env.

### 2. Actions và game flow diagram
* Actions:
 Gồm tất các cả các hành động mà Agent có thể thực hiện trong game.
 Khi thiết kế, các actions được kí hiệu là các số tự nhiên tăng dần, bắt đầu từ 0
cho đến n-1, với n là “tổng số actions có thực hiện trong game”.

* Game flow diagram: thể hiện mối quan hệ giữa env và actions, từ khi bắt đầu game đến
lúc kết thúc game:
  Với env đã biết thì Agent có thể thực hiện những actions nào.
  Với mỗi action thì env sẽ thay đổi như thế nào.

### 3. State
* Là trạng thái của env mà Agent có thể quan sát được.
* Mô phỏng bằng duy nhất một numpy array, một chiều.
* Về các dữ liệu có tính chất phân loại khi đưa từ env vào state
* State của agent ở các vị trí khác nhau phải có chung một cách biểu diễn

## 2. Xây dựng các hàm trong hệ thống
### 2.1  initEnv
* Đầu vào: không.
* Đầu ra: Một hoặc nhiều array (tùy thuộc vào thiết kế env trong phần 1a.).
* Trả về env ở trạng thái ban đầu.
### 2.2  getAgentState
* Đầu vào: env.
* Đầu ra: array, float64.
* Trả về state như đã thiết kế trong phần 1c.
### 2.3  getActionSize
* Đầu vào: không.
* Đầu ra: int64.
* Trả về giá trị bằng tổng số action có thể thực hiện.
### 2.4  getValidActions
* Đầu vào: state.
* Đầu ra: array có độ dài bằng getActionSize(), int64.
* Trả về array, giá trị bằng 1 tại những action có thể thực hiện được, còn lại bằng 0.
### 2.5  stepEnv
* Đầu vào: env, action.
* Đầu ra: env mới.
* Trả về env ở trạng thái mới sau khi áp dụng action.
### 2.6  getAgentSize
* Đầu vào: không.
* Đầu ra: int64.
* Trả về giá trị bằng tổng số Agent tham gia đấu.
### 2.7  checkEnded
* Đầu vào: env.
* Đầu ra: int64.
* Trả về giá trị, -1 nếu chưa kết thúc game, từ 0 đến getAgentSize()-1 nếu có người chiến
thắng (giá trị chỉ định người chiến thắng).
### 2.8  getReward
* Đầu vào: env.
* Đầu ra: int64.
* Trả về giá trị, -1 nếu chưa kết thúc game, từ 0 đến getAgentSize()-1 nếu có người chiến
thắng (giá trị chỉ định người chiến thắng).
### 2.9  getStateSize
* Đầu vào: không.
* Đầu ra: int64.
* Trả về giá trị bằng độ dài của state.
### 2.10  one_game
### 2.11  n_games
### 2.12  Run

## 3. Test lại hệ thống
### 3.1 Test bằng hàm trong hệ thống
### 3.2 Test bằng cách viết hệ thống đồ hoạ
