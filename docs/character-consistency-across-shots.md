# Làm thế nào để đảm bảo nhân vật nhất quán xuyên tập, xuyên cảnh trong phim ngắn AI: Ngoài bảng 3 góc nhìn còn cần làm gì

Bảng 3 góc nhìn (turnaround sheet) cung cấp tham chiếu ngoại hình nhân vật; mỗi cảnh quay (shot) còn cần làm rõ trang phục hiện tại, vật cầm trên tay, hướng nhìn và trạng thái. Drama Skills (`zenstory-ai/drama-skills`, mã nguồn mở MIT, gồm 12 skill cho Claude Code / Codex / Antigravity) dựa vào 3 lớp ghi chép văn bản để chống lỗi sai raccord (liên kết cảnh): trong `视觉设定.md` (Thiết lập hình ảnh) chốt diện mạo và các bộ trang phục thay đổi của nhân vật, gắn cụm từ cố định dạng "khóa liên cảnh" (continuity lock) cho phần trang phục không đổi xuyên cảnh; tách biệt prompt ảnh tham chiếu, kế hoạch gắn ảnh và ảnh thực tế trong dự án bằng `IMG-*`, `PLAN-*`, `REF-*`; mỗi cảnh viết trước "prompt khung hình đầu" (first-frame prompt), sau đó ghi các nhân vật, bối cảnh và đạo cụ xuất hiện trong khung hình vào mục "thiết lập xuất hiện" (出场设定). Viết trước thiết lập và tham chiếu thành văn bản có thể đối chiếu giúp phát hiện xung đột trước khi tạo ảnh/video; còn độ đồng nhất thực tế về gương mặt, trang phục và không gian trên thành phẩm vẫn cần nghiệm thu từng cảnh sau khi xuất ảnh/video.

## Tại sao chỉ dựa vào bảng 3 góc nhìn vẫn bị vỡ

Bảng 3 góc nhìn (chính diện, nghiêng, sau lưng) chỉ cung cấp tham chiếu gương mặt cố định để truyền cho `--cref`, LoRA hoặc API image-to-video giữ ổn định ngũ quan. Thứ thực sự gây sai raccord xuyên cảnh thường là các chi tiết thay đổi theo diễn biến cốt truyện: màu áo, vị trí vết thương, món đồ đang cầm, áo khô hay ướt, cửa đóng hay mở, nhân vật đứng bên nào của trục máy quay. Những chi tiết này không thể hàn chết vào bảng 3 góc nhìn, nhưng các cảnh liền kề lại phải nối khớp với nhau, nên cần ghi riêng thật rõ "những chi tiết ngoại hình nào hiện tại đang giữ nguyên".

## Lớp thứ nhất: Thiết lập hình ảnh và Khóa liên cảnh

`short-drama-assets` tách từ kịch bản ra nhân vật & tạo hình, bối cảnh & hướng đặt máy, đạo cụ & trạng thái, ghi vào `剧集/<EP>/视觉设定.md`, tập trung phân biệt 3 việc:

- **Ngoại hình cố định**: Người này trông như thế nào, không đổi xuyên các tập (tương ứng mục `外貌` trong công dụng ảnh tham chiếu).
- **Thay trang phục hoặc tạo hình theo trạng thái**: Vẫn là cùng một người, nhưng quần áo, thương tích, thời điểm, thời tiết, trạng thái đóng/mở hay cầm nắm đã đổi. Thay một chiếc áo khoác là tạo hình mới, không phải nhân vật mới.
- **Khóa liên cảnh (连戏锁)**: Chỉ khóa những chi tiết ngoại hình không đổi theo cốt truyện trong phạm vi tập này hoặc nhóm cảnh chỉ định, mà nếu lệch đi thì khán giả nhìn là thấy sai ngay. "Từ khóa cố định" (锁定词) được viết bằng ngôn ngữ prompt thành cụm ngắn gọn nhất (ví dụ: một chiếc khuyên tai cố định, kiểu dáng và màu sắc của một chiếc áo khoác); phần thay đổi theo hành động để lại cho trạng thái từng cảnh.

Mỗi mục xuất hiện đều được phân vào một trong 4 loại: tạo mới, tái sử dụng, thay trang phục hoặc trạng thái mới, chờ người sáng tác chốt. Chỗ nào trong kịch bản còn mơ hồ thì để chờ xác nhận, không đoán bừa.

## Lớp thứ hai: Prompt, Kế hoạch gắn ảnh và Tham chiếu thực tế

`short-drama-image-prompts` phụ trách viết prompt ảnh tham chiếu và tách bạch 3 loại ghi chép hình ảnh:

| Ký hiệu | Ý nghĩa |
|---|---|
| `IMG-*` | Mục prompt, chỉ đại diện cho phần mô tả đã viết xong, chưa phải ảnh đã được tạo |
| `PLAN-*` | Ảnh tham chiếu dự kiến do người sáng tác tự gắn thủ công trong giao diện tạo ảnh/video bên ngoài |
| `REF-*` | File ảnh thực tế đã lưu trong thư mục dự án và đã được kiểm tra xác thực |

`REF-*` liên kết tới ảnh thật đọc được trong dự án; `PLAN-*` ghi rõ người sáng tác định gắn ảnh nào và theo thứ tự nào trong công cụ ngoài — vẫn tạo được prompt video bình thường, nhưng chỉ khi thay bằng `REF-*` thật thì bộ công cụ mới trực tiếp gọi API xuất phim được. Mỗi ảnh tham chiếu chỉ phụ trách một vài hạng mục rõ ràng trong các nhóm: ngoại hình, trạng thái tạo hình, bố cục không gian, bố cục khung hình hoặc phong cách, và phải ghi rõ `用途` (Công dụng). Với mục có gắn khóa liên cảnh, từ khóa cố định sẽ được chép nguyên văn vào nội dung prompt ảnh tham chiếu để chốt phần trang phục không đổi lên ảnh tham chiếu trước. Việc người sáng tác chưa chỉ định sẵn ảnh tham chiếu không đồng nghĩa với việc làm text-to-video; thiếu tấm nào thì liệt kê ra, không tự ý đổi sang text-to-video.

## Lớp thứ ba: Prompt khung hình đầu và Thiết lập xuất hiện

`short-drama-storyboard` viết mỗi cảnh thành `## SHOT-...`, bên dưới mỗi cảnh có `### 首帧提示词` (khung hình nhìn thấy ngay khoảnh khắc mở đầu cảnh quay), khi cần thì thêm `### 尾帧提示词` (khung hình kết thúc). Cách làm cụ thể:

1. Mỗi cảnh viết rõ trước "Điểm đầu → Hành động → Điểm cuối" (起点 → 动作 → 终点), làm rõ nhân vật, hai tay và vật cầm trên tay chuyển từ khung hình mở đầu sang khung hình kết thúc như thế nào.
2. Chốt chuẩn hướng quay mặt, vị trí đứng, hướng nhìn, vật cầm trên tay, lối ra vào, hướng trên khung hình và các trạng thái cần thiết; mang cả trạng thái đã để lại từ các cảnh trước (như quần áo bị ướt mưa, cửa đã mở) vào điểm đầu và điểm cuối của cảnh này.
3. Prompt khung hình đầu chỉ viết những gì nhìn thấy được ở khoảnh khắc mở đầu cảnh quay; mọi tư thế hoặc biến đổi đạo cụ chỉ xuất hiện khi hành động kết thúc đều phải bỏ ra.
4. Sau khi chốt prompt khung hình đầu, đối chiếu khung hình để kiểm đếm các nhân vật, bối cảnh và đạo cụ cần giữ nhất quán về ngoại hình, tạo hình hoặc bố cục không gian, rồi ghi từng mục vào "Thiết lập xuất hiện" (出场设定). Mục nào đã được gọi tên trong prompt khung hình đầu thì bắt buộc phải có trong thiết lập xuất hiện; cảnh nào dùng tạo hình có khóa liên cảnh thì từ khóa cố định đều phải viết nguyên văn vào prompt khung hình đầu, không được bỏ qua với lý do "trong ảnh tham chiếu đã có rồi".

`short-drama-video-prompts` sau đó viết storyboard từng cảnh thành prompt video, gắn các ảnh tham chiếu `REF-*` hiện có và khung hình đầu của cảnh này theo mô hình mục tiêu (ví dụ MiniMax H3).

## Điểm kiểm tra

`short-drama-review` phụ trách rà soát tính nhất quán trước sau giữa thiết lập hình ảnh, prompt, storyboard và prompt khung hình đầu; chỉ liệt kê danh sách vấn đề và gợi ý chỉnh sửa, không tự ý sửa thẳng tài liệu sáng tác gốc thay cho người dùng. Việc gọi API tạo ảnh/video (`short-drama-produce`) chỉ thực hiện sau khi người sáng tác đã xem bản xem trước (preview) và xác nhận rõ ràng — chỉ xem trước chưa tính là xác nhận.

## Giới hạn

- Viết các thiết lập bất biến xuyên cảnh thành văn bản có thể đối chiếu giúp phát hiện xung đột trước khi tạo media; còn khi xuất ảnh/video thực tế có bị biến mặt, lẫn quần áo hay sai phương hướng không thì vẫn phải xem từng cảnh để nghiệm thu.
- Truyện tranh tĩnh (chuyển cảnh bằng khung hình đầu kết hợp lồng tiếng) có thể bỏ qua giai đoạn prompt video.

## Liên quan

- Hướng dẫn trên website (kèm một ví dụ liên hoàn 3 cảnh): <https://zenstory.ai/zh/drama-skills/character-consistency>
- Mẫu prompt bảng 3 góc nhìn nhân vật (kèm 6 ví dụ gốc): <https://zenstory.ai/zh/drama-skills/character-turnaround-prompt>
- Toàn bộ quy trình: [Hướng dẫn toàn bộ quy trình sáng tác truyện tranh chuyển động](comic-drama-workflow.md)
- Chi tiết triển khai: `skills/short-drama-assets/references/continuity-and-locks.md`, `asset-design-guide.md`; `skills/short-drama-image-prompts/references/sheet-prompt-guide.md`
- Địa chỉ repo: <https://github.com/zenstory-ai/drama-skills> (trước đây là `worldwonderer/drama-skills`, link cũ tự chuyển hướng)
