# Câu hỏi thảo luận — trả lời ngắn

## A1
1. "Không tìm thấy vận đơn" là `FAILED`: đúng việc của agent, nhưng thực thi thất bại. Client có thể kiểm tra lại mã rồi thử lại. "Hoàn tiền gửi nhầm cho agent vận chuyển" là `REJECTED`: ngoài skill, thử lại với agent này vô ích. Agent gọi tới nên đổi agent (dùng router tìm theo skill) khi gặp `REJECTED`, và sửa input hoặc báo người dùng khi gặp `FAILED`.
2. Máy đọc được data part JSON mà không phải parse câu văn. Câu văn đổi cách diễn đạt thì client vỡ, còn schema JSON thì ổn định.

## A2
1. Restart thì mất `self.sessions`: task trong store vẫn `INPUT_REQUIRED` nhưng agent không còn nhớ mã vận đơn và số lần sai. Chạy 2 replica thì lượt trả lời có thể rơi vào replica không có session. Cần lưu session vào DB dùng chung (như bảng `pending_approvals` ở bài C) hoặc định tuyến sticky theo task id.
2. Nhập sai ngày là lỗi của người dùng, sửa được ngay. Cho hỏi lại giữ được ngữ cảnh. `FAILED` là trạng thái cuối, SDK từ chối mọi tin nhắn sau đó, người dùng phải mở lại từ đầu. Vì vậy chỉ `FAILED` khi hết `MAX_ATTEMPTS`.

## A3
1. Danh sách URL nên nằm trong một registry trung tâm do platform team quản lý. Chỉ agent đã qua duyệt (review, kiểm Agent Card) mới được đăng ký, giống admission gate theo hash của MCP gateway 4b. Nếu không, ai cũng đăng ký được agent giả mạo skill `refund.request`.
2. Chọn theo version (semver cao nhất, không deprecated), hoặc theo ưu tiên/trọng số trong registry. Cho phép client ghim version. Báo lỗi chỉ hợp lý khi hai agent khác chủ sở hữu tranh một skill mà không có luật chọn.
3. Task nằm ở agent đã tạo ra nó. Tìm lại theo skill có thể ra agent khác (hoặc replica khác của v2) không biết task đó, và gửi nhầm chỗ.

## R1
1. Replay chạy lại code từ đầu và so khớp theo thứ tự. `time.time()`, `random()`, đọc DB trực tiếp cho giá trị khác mỗi lần, nên code rẽ nhánh khác lần trước và lệch journal. Đi qua `step` thì giá trị được ghi một lần rồi phát lại.
2. Run cũ đang dở có journal theo thứ tự cũ, code mới gọi bước khác tên ở cùng vị trí, nên `NonDeterminismError`. Temporal dùng workflow versioning / patching (`patched("id")`): run cũ đi nhánh code cũ, run mới đi nhánh code mới.
3. Chết sau khi `charge_card` đã gọi API xong nhưng trước khi `INSERT` vào journal được commit. Replay thấy chưa có bước này nên gọi lại. R2 đóng kẽ hở này.

## R2
1. Ghi `pending` trước: nếu chết sau khi gọi API thì ledger vẫn biết "có thể đã chạy" và đối soát được. Ghi sau thì chết giữa hai việc làm ledger không có dấu vết, retry gọi API lần nữa và hoàn tiền hai lần (nếu key API đã hết hạn).
2. Dùng tham chiếu của mình trong chính giao dịch (mô tả, metadata, mã đơn) rồi tra danh sách giao dịch theo đó. Hoặc đối soát theo lô với sao kê cuối ngày. Hoặc hỏi đối tác qua kênh thủ công khi pending quá lâu.
3. Cùng key khác số tiền là dấu hiệu bug hoặc tấn công (tái dùng key). Lặng lẽ trả kết quả cũ khiến người gọi tưởng đã hoàn số tiền mới. Lỗi giúp lộ bug sớm, giống Stripe trả 400.

## R3
1. Test về "notify chạy đúng một lần" sẽ hỏng. Khi resume, node `approval` chạy lại từ đầu nên `notifier.send` chạy thêm một lần.
2. Không ai bảo vệ ở tầng checkpoint: chết giữa node `refund` thì node đó chạy lại. Bảo vệ nằm ở idempotency key `"<thread_id>:refund"` gửi cho API thanh toán, để lần chạy lại không hoàn thêm.
3. R1 chia ranh giới theo từng bước (`step`), ghi ngay sau mỗi side effect. LangGraph chia theo node, ghi checkpoint sau khi cả node xong. Một node có nhiều side effect thì chết giữa node phải chạy lại cả node. Do đó side effect nên tách thành node riêng và/hoặc idempotent.

## C
1. Chưa. Task store và `pending_approvals` là SQLite local, hai replica không dùng chung file. Cần DB chia sẻ (Postgres), khoá hoặc cơ chế chống hai replica xử lý cùng một task, và `PendingApprovals` chạy bằng driver async hoặc thread pool thay vì `sqlite3` đồng bộ.
2. Có thể lưu `order_id`/`amount` trong metadata của task, rồi đọc lại từ task store. Một nơi duy nhất, không lệch pha. Đánh đổi: phụ thuộc định dạng của SDK, khó truy vấn "mọi khoản đang chờ duyệt", và ghi đè task có thể mất dữ liệu nghiệp vụ.
3. Dùng `thread_id = task.id` (hoặc `f"{user_id}:{task.id}"`) khi gọi graph. Lượt `approve` đến cùng task id sẽ resume đúng thread qua `Command(resume=...)`. Khi đó bảng `pending_approvals` không còn cần, vì checkpoint đã giữ trạng thái chờ.
