# TỔNG HỢP HƯỚNG DẪN CODE HỆ THỐNG
Link git hệ thống mẫu: [RockPaperScissors](https://github.com/ngoxuanphong/ENV/tree/main/Base/RockPaperScissors)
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

### 2. Actions
* Actions:
 Gồm tất các cả các hành động mà Agent có thể thực hiện trong game.
 Khi thiết kế, các actions được kí hiệu là các số tự nhiên tăng dần, bắt đầu từ 0
cho đến n-1, với n là “tổng số actions có thực hiện trong game”.


### 3. State
* Là trạng thái của env mà Agent có thể quan sát được.
* Mô phỏng bằng duy nhất một numpy array, một chiều.
* Về các dữ liệu có tính chất phân loại khi đưa từ env vào state
* State của agent ở các vị trí khác nhau phải có chung một cách biểu diễn

## 2. Xây dựng các hàm trong hệ thống

|Function       |Input          |Input Description|Ouput            |Output Description|
|:-------       |:-----------   |:-----------     |:----------      |:----------       |
|initEnv        |None           | np.array 1D     | np.array 1D     |env ở trạng thái ban đầu|
|getAgentState  |np.array 1D    | env hiện tại    | np.array 1D     |state agent ở trạng thái hiện tại|
|stepEnv        |np.array 1D    | env hiện tại    | np.array 1D     |env ở trạng thái mới sau khi áp dụng action|
|getValidActions|np.float64     | state           |np.float64       |Action có thể hành động|
|getReward      |np.float64     | state           |int              |1: win, 0: loss, -1: Chưa kết thúc|
|getActionSize  |None           |                 |int              |Tổng số action|
|getStateSize   |None           |                 |int              |Size của state array|
|getAgentSize   |None           |                 |int              |tổng số Agent tham gia đấu|
|checkEnded     |np.array 1D    |env              |int              |-1 chưa kết thúc game, 0 -> n: index của người thắng|
|one_game       |               |                 |                 |Một ván chơi|
|n_games        |               |                 |                 |n ván chơi, n là số ván ở đầu vào|
|Run            |Agent, int, any, int|Agent, số trận chơi, file data agent, level|                 |Hàm để bắt đầu sử dụng hệ thống|



## 3. Test lại hệ thống
### 3.1 Test bằng hàm trong hệ thống
Đây là thủ tục bắt buộc để kiểm tra sau khi làm một hệ thống
Hàm trả về thông tin đúng sai các quy định của hệ thống, nếu có lỗi sẽ trả ra các lỗi đang có
Các bài test đang có trong hệ thống:
- Check độ dài State thay đổi trong quá trình chạy
- Check độ dài Actions thay đổi trong quá trình chạy
- Check đâu ra có đúng tiêu chuẩn 0, 1 hay không
- Check State âm
- Check chạy với agent numba và không numba
- Check số trận kết thúc khác với tổng số ván chơi
- Check số trận thắng khi dùng getReward với số ván thắng khi trả ra khi dùng numba_main_2
- Check getValidActions không bị lỗi khi nhập state bất kỳ

#### 3.1.1 import check_env
```python 
from setup import make
from tests.CheckEnv import check_env

env = make("RockPaperScissors")
print(check_env(env))
```
#### 3.1.2 test bằng pytest
trên terminal
```
pip install pytest
pytest
```


### 3.2 Test bằng cách mô phỏng lại trực tiếp
Khi code một hệ thống mới, có thể test lại bằng cách mô phỏng lại một ván chơi gồm n người chơi với nhau, kiểm tra lại luật chơi

### 3.3 Test lại bằng hệ thống đồ hoạ
- Tạo một hệ thống mô phỏng đồ hoạ theo [hướng dẫn](https://github.com/ngoxuanphong/ENV/wiki/MakeGraphics)
- Kiểm tra lại một ván game

## 4. Quy trình xây dựng một hệ thống
(Ví dụ cụ thể với RockPaperScissors hay RPS)
### 4.1 Tìm hiểu luật chơi và hiểu game:
- Cần nắm được các tình huống có thể xảy ra trong game từ cơ bản đến phức tạp
> Đối với RPS có luật chơi rất đơn giản, các người chơi sẽ đưa ra lựa chọn (kéo, búa, bao) và so sánh với nhau: Kéo sẽ thắng bao, bao sẽ thắng búa, búa sẽ thắng kéo. Còn nếu 2 người chơi đưa ra lựa chọn giống nhau thì hòa và tiếp tục chơi lượt mới đến khi tìm được người chiến thắng.
### 4.2 Thiết kế, xây dựng các array (env, state, actions):
- `env`: Các thành phần trong game dưới góc nhìn của người quan sát trận đấu (người biết tất cả mọi thứ về trận đấu – không phải người chơi)
- `state`: Các thành phần của game dưới góc nhìn của người đang chơi (thông tin này được lấy từ env)
- `actions`: Tất cả những hành động có thể mà người chơi có thể thực hiện khi chơi.
- _Tùy vào đặc thù mỗi game mà chúng ta có thể đưa ra các thành phần trong env, state, actions sao cho hệ thống có thể luân chuyển dễ dàng giữa các phần, dễ viết code và vẫn giữ đúng bản chất của trò chơi, đặc biệt từ những thành phần đó phải tái hiện lại được ván đấu thông qua hệ thống đồ họa. --> có thể vẽ sơ đồ khối để mô tả hoạt động của hệ thống game mà bạn muốn thiết kế để có cái nhìn tổng quan trước khi bắt đầu code._
> **Cụ thể, đối với game RPS:**
> - `env`: người quan sát trận đấu sẽ biết được: Lựa chọn của tất cả người chơi, số lượng lượt đã chơi, đang đến lượt chơi của ai, người chiến thắng, trò chơi kết thúc chưa…
> - `state`: người chơi sẽ biết được lựa chọn của họ và đến phase so sánh thì sẽ biết lựa chọn của cả đối phương, …
> - `action`: người chơi có thể đưa ra 3 sự lựa chọn: Kéo, búa, bao…
> - Đó là những yếu tố cơ bản nhất, tiếp theo chúng ta cần tổng hợp chúng dưới dạng các array và bổ sung thêm vài yếu tố nữa để hệ thống có thể hoạt động dễ dàng. (xem [README](https://github.com/ngoxuanphong/ENV/tree/main/Base/RockPaperScissors/README.md) )
> * _Tại sao lại có thêm **action confirm** ( action = 3)_: Khi người chơi nhận được state mà chỉ thực hiện được **confirm**, khi đó cho phép người chơi biết được lựa chọn của tất cả mọi người, kết quả của lượt đấu này, hơn nữa là state này sẽ giúp hệ thống đồ họa hiện thị ra những thông tin đó giúp quan sát ván đấu đầy đủ hơn. Nếu không có action này thì người chơi sẽ chỉ nhận state ở phase lựa chọn kéo, búa, bao (không được phép biết lựa chọn của đối phương).
### 4.3 Viết code theo format với thiết kế đã xây dựng:
Link git hệ thống mẫu: [RockPaperScissors](https://github.com/ngoxuanphong/ENV/tree/main/Base/RockPaperScissors)
- `initEnv()`: Khởi tạo trạng thái ban đầu (env) của trò chơi.
- `getAgentState(env)`: trả về array State, thông tin state được lấy từ trạng thái của trò chơi (env) tại thời điểm lấy. 
> - **Chú ý:** state là trạng thái trò chơi dưới góc nhìn của người chơi
> - **Env và state là khác nhau**: Env thì luôn biết được những lựa chọn mà người chơi đưa ra, nhưng state thì chỉ đến phase so sánh thì mới có thể biết đối phương đưa ra lựa chọn nào.
- `getValidActions(state)`: trả về array validActions (chỉ chứa những giá trị 0, 1 – với validActions[k] = 1 thì hành động k có thể thực hiện ngược lại thì = 0), người chơi đưa ra những hành động có thể thực hiện tại state nhận được. 
> Cụ thể, ở phase đưa ra lựa chọn, người chơi có thể chọn một trong các hành động: Lựa chọn kéo, búa, bao… (validActions = [1, 1, 1, 0] ) ; còn ở phase xác nhận thì người chơi chỉ có thể thực hiện hành động confirm (validActions = [0, 0, 0, 1] )
- `stepEnv(action, env)`: Từ action nhận được, phương thức này sẽ thực hiện trò chơi theo hành động đó (tức biến đổi env) để đưa ra trạng thái env mới. Đây là một hàm khó tạo nhất trong hệ thống, cần sự am hiểu trò chơi để có thể đưa ra đầy đủ các trường hợp giúp trò chơi hoạt động đúng.
> Cụ thể, khi hành động là 0 or 1 or 2 (lựa chọn kéo, búa, bao) thì ta phải xem hiện tại là lượt chơi của ai (hay tìm người đưa ra hành động) sau đó nhớ lựa chọn của người chơi đó. Sau khi xong thì phải chuyển sang người chơi khác …
- `checkEnded(env)`: trả về một số là số thứ tự của người chơi chiến thắng. ( -1 là game chưa kết thúc, 0… n là người chơi chiến thắng)
- `getReward(state)`: trả về một giá trị để thể người chơi ứng với state này có chiến thắng hay không ( -1 là game chưa kết thúc, 0 là thua, 1 là thắng)
- `one_game(…)`: Từ những hàm đã xây dựng trên, sẽ được dùng để thực thi 1 ván của trò chơi. 
> Cụ thể hơn, đầu tiên là khởi tạo trạng thái trò chơi bằng initEnv(), sau đó cho thực hiện vòng lặp while với điều kiện dừng khi trò chơi vượt quá giới hạn nào đó (trong RPS, t giới hạn số lượt chơi < 100). Cho mỗi người chơi nhận state, đưa ra hành động, sau đó môi trường nhận hành động và biến đổi… cứ như vậy đến khi tìm được người chiến thắng thì thoát khỏi vòng lặp. Cuối cùng hệ thống cần yêu cầu mỗi người chơi thực hiện một turn cuối, và hàm này trả về người chiến thắng.
- `n_games(…)`: thực hiện n ván chơi và trả ra số trận thắng của agent p0. 
> `List_other` là array sắp xếp lại vị trí của các agent trong đó agent p0 có giá trị -1 , các agent khác có giá trị là 1…n ( ví dụ List_other = [-1, 1, 2, 3] or [ 1, 3, -1, 2] … đối với hệ thống game 4 người chơi, trong RPS thì List_other = [-1, 1] or [1, -1] ).
- `Phần còn lại` thì hầu hết các hệ thống đều cơ bản là như nhau, nhưng chúng ta cũng nên cần chú ý kiểm tra vì có thể có sự khác biệt ở một vài điểm ( ví dụ số lượng agent và perData truyền vào n_game là khác nhau).
### Để hiểu rõ hơn bạn đọc cần xem kĩ hệ thống mẫu, và nếu có bất kì thắc mắc nào hãy gửi tới chúng tôi để được giải đáp sớm nhất.

