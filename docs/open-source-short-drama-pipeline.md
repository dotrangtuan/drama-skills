# Quy trình làm phim ngắn AI mã nguồn mở: kịch bản, thiết lập hình ảnh, storyboard, prompt rồi mới sản xuất

Drama Skills (`zenstory-ai/drama-skills`) là bộ 12 agent skill mã nguồn mở theo giấy phép MIT dành cho Claude Code, Codex và Antigravity, giúp đưa một bộ phim ngắn hoặc truyện tranh chuyển động (motion comic / 漫剧) từ ý tưởng hoặc tiểu thuyết thành kịch bản phân tập, bảng thiết lập hình ảnh, storyboard kèm prompt khung hình đầu, cùng các prompt ảnh và video sẵn sàng sao chép. Các giai đoạn cốt lõi của từng tập ghi file Markdown vào `剧集/<EP>/`; việc tạo media chỉ chạy sau khi người sáng tác xác nhận rõ ràng lô tác vụ đã xem trước. Các interface nhà cung cấp tùy chọn bao gồm Seedance, OpenAI GPT Image, video MiniMax H3, giọng nói MiniMax Speech và nhạc MiniMax Music.

Hướng dẫn quy trình đầy đủ: [Hướng dẫn toàn bộ quy trình sáng tác truyện tranh chuyển động](comic-drama-workflow.md)

## "Trình tạo" ở đây có nghĩa là gì

Mỗi giai đoạn phụ trách một quyết định sáng tác và ghi lại vào tài liệu tương ứng:

```text
ý tưởng / tiểu thuyết / kịch bản có sẵn
        │
        ├─ phân tích tiểu thuyết, phân tích phim đối chiếu, phát triển câu chuyện (đều tùy chọn)
        ▼
      剧本.md            kịch bản phân tập
        ▼
    视觉设定.md          bảng thiết lập hình ảnh: ngoại hình nhân vật, biến thể, khóa liên cảnh
      ├──────────────┐
      ▼              ▼
图片提示词.md       分镜.md   storyboard kèm prompt khung hình đầu từng cảnh
                      ▼
                 视频提示词.md   prompt video từng cảnh (bỏ qua nếu làm motion comic tĩnh)
                      │
              xem trước → xác nhận rõ ràng → sản xuất → dựng phim → kiểm duyệt
```

Năm tài liệu Markdown cốt lõi lưu giữ các quyết định sáng tác của mỗi tập. Khâu dựng phim và kiểm duyệt (khi được yêu cầu) sẽ bổ sung danh sách dựng hoặc báo cáo phát hiện lỗi riêng; chúng không thay thế các tài liệu nguồn trên.

## 12 kỹ năng (skills)

| Kỹ năng | Vai trò |
|---|---|
| `short-drama` | Khởi tạo hoặc tiếp tục dự án, điều hướng giai đoạn tiếp theo, định tông hình ảnh (lookdev), bàn làm việc cục bộ |
| `short-drama-novel-analyze` | Phân tích chỉ đọc một tiểu thuyết dài: chỉ mục chương, giá trị chuyển thể, vai trò từng chương, đề xuất phân tập |
| `short-drama-develop` | Kế hoạch chuyển thể bám nguyên tác, thiết lập xung đột cốt lõi & nhịp độ, đề cương phân tập, lời đạo diễn, hướng dẫn thể loại & hook |
| `short-drama-write` | Kịch bản phân tập quay được với các nhịp nhân quả rõ ràng; cũng có thể định dạng lại kịch bản có sẵn mà không viết lại nội dung |
| `short-drama-assets` | Nhân vật và tạo hình, địa điểm và góc nhìn, đạo cụ và trạng thái, khóa liên cảnh (các cụm từ tạo hình được khóa cố định) |
| `short-drama-image-prompts` | Khung hình phong cách định tông (lookdev), prompt bảng tham chiếu nhân vật/địa điểm/đạo cụ |
| `short-drama-storyboard` | Danh sách cảnh quay kèm mục đích kịch tính, tính liên tục không gian, prompt khung hình đầu |
| `short-drama-video-prompts` | Diễn biến hành động từng cảnh, diễn xuất, chuyển máy, âm thanh, nhóm gộp nhiều cảnh `GROUP-*`, khung mở đầu và kết thúc; kế hoạch nhạc nền theo dòng thời gian |
| `short-drama-produce` | Xem trước và chạy các tác vụ ảnh, video (gồm cả nhóm `GROUP-*`), TTS hoặc nhạc đã xác nhận qua interface nhà cung cấp bên ngoài có hỗ trợ chạy tiếp từ điểm dừng |
| `short-drama-edit` | Điểm vào và điểm ra (cảnh đơn hoặc clip `GROUP-*`), thứ tự cảnh, tính đầy đủ lời thoại, phụ đề, độ lớn âm thanh, render |
| `short-drama-breakdown` | Đo lường phim chuẩn đối chiếu và so sánh với kế hoạch hoặc tư liệu của dự án trên cùng thước đo; đồng thời dịch ngược video tham chiếu thành kịch bản, thiết lập hình ảnh và prompt chuẩn |
| `short-drama-review` | Kiểm duyệt cấu trúc và tính liên tục; ghi nhận các phát hiện, không tự ý sửa file nguồn |

## Điều gì giúp mọi thứ ăn khớp xuyên suốt các cảnh

Ba cơ chế, tất cả đều nằm trong file Markdown thuần túy:

- **Khóa liên cảnh** (`连戏锁`). Bảng thiết lập hình ảnh chỉ khóa các chi tiết ngoại hình không đổi theo cốt truyện (một chiếc khuyên tai cố định, màu sắc và kiểu dáng chiếc áo khoác) và để phần trạng thái thay đổi cho ghi chú từng cảnh. Mỗi **từ khóa cố định** (`锁定词`) được viết thành cụm danh từ ngắn để dán nguyên văn vào prompt.
- **Prompt, kế hoạch và tham chiếu**. `IMG-*` định danh một mục prompt. `PLAN-*` cho người sáng tác biết cần gắn ảnh gì trong công cụ tạo media bên ngoài. `REF-*` liên kết một file ảnh thật trong dự án. Cả kế hoạch lẫn tham chiếu đều dùng được khi viết prompt video; còn để chạy tác vụ qua công cụ sản xuất của bộ skill này thì cần có file `REF-*` đọc được trên ổ đĩa.
- **Prompt khung hình đầu cộng thiết lập xuất hiện**. Mỗi cảnh viết chính xác hình ảnh khung mở đầu (`首帧提示词`), sau đó liệt kê mọi nhân vật, địa điểm và đạo cụ trong khung hình đó cần giữ nhất quán về ngoại hình, trạng thái tạo hình hoặc bố cục không gian (`出场设定`). Bất kỳ mục nào được gọi tên trong prompt khung hình đầu đều phải xuất hiện trong `出场设定`.

Chi tiết xem tại [Làm thế nào để đảm bảo nhân vật nhất quán xuyên tập, xuyên cảnh](character-consistency-across-shots.md).

## Ranh giới sản xuất và kiểm duyệt

- Khâu sản xuất media chỉ gọi interface nhà cung cấp bên ngoài sau khi bạn xác nhận rõ ràng lô tác vụ đã xem trước. Một bản xem trước, một câu "tiếp tục", hay một ghi chú ngân sách không được tính là xác nhận.
- Kiểm duyệt ghi lại các phát hiện và yêu cầu chỉnh sửa; người sáng tác là người đưa ra quyết định sáng tác cuối cùng.
- Ngôn ngữ: file skill và tên tài liệu chuẩn dùng tiếng Trung; ghi chú và báo cáo kiểm duyệt hướng tới người sáng tác tuân theo `short-drama.json#/language` (hoặc ngôn ngữ hiện tại của người dùng). Prompt ảnh và khung hình đầu tuân theo `format.prompt_language` của dự án; prompt video dùng `video_prompt_language` của cấu hình mô hình mục tiêu khi có thiết lập, nếu không sẽ lùi về `format.prompt_language`. Lời thoại nhân vật giữ nguyên ngôn ngữ của kịch bản.

## Cài đặt và yêu cầu đầu tiên

```bash
npx skills add zenstory-ai/drama-skills -y -g
```

Sau đó, trong Agent tại một thư mục dự án trống (thêm tiền tố skill của môi trường bạn dùng — `/` trong Claude Code / Antigravity, `$` trong Codex, hoặc tên skill trực tiếp trong các runtime Agent Skill khác):

```text
Dùng short-drama khởi tạo một dự án phim ngắn thể loại đô thị vả mặt, khung hình dọc 9:16
Dùng short-drama-write viết tập 1: anh giao hàng bị quản lý sỉ nhục ở nhà hàng sang trọng, liền lộ thân phận chủ tịch hội đồng quản trị tập đoàn
```

Một ví dụ công khai hoàn chỉnh của một tập phim, từ kịch bản đến prompt, nằm tại [`examples/creator-first/EP001/`](../examples/creator-first/EP001/).

## Liên quan

- Kho lưu trữ: [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) (trước đây là `worldwonderer/drama-skills`; các link cũ tự chuyển hướng)
- Hướng dẫn trên website: [Novel to short drama](https://zenstory.ai/drama-skills/novel-to-short-drama), [Character consistency](https://zenstory.ai/drama-skills/character-consistency)
- Các dự án cùng hệ sinh thái: viết tiểu thuyết mạng (`oh-story-claudecode`), chuyển thể tiểu thuyết thành game (`novel-to-game`), tóm tắt/thuyết minh video (`video-recap-skills`), plugin DeepSeek Harness (`oh-story-dsh`), bàn làm việc web (`zenstory`)
