# Hướng dẫn toàn bộ quy trình sáng tác truyện tranh chuyển động

Quá trình sáng tác cốt lõi duy trì 5 tài liệu Markdown theo nhu cầu để ghi nhận lần lượt kịch bản, thiết lập hình ảnh, storyboard và prompt; khi bước vào dựng ghép hoặc cần kiểm tra toàn tập thì viết bổ sung danh sách dựng hoặc báo cáo kiểm duyệt tương ứng.

## Nhìn một lần là hiểu

```text
Ý tưởng / Nguyên tác / Kịch bản có sẵn
        │
        ├─ Phân tích nguyên tác, phân tích đối chiếu, phát triển câu chuyện (đều tùy chọn)
        ▼
      剧本.md (Kịch bản)
        ▼
    视觉设定.md (Thiết lập hình ảnh)
      ├──────────────┐
      ▼              ▼
图片提示词.md       分镜.md (Storyboard)
(Prompt ảnh)          ▼
                 视频提示词.md (Prompt video - Motion comic động)
                      │
                      └─ Motion comic tĩnh: chuyển khung hình đầu + lồng tiếng, có thể bỏ qua
      └──────────────┬──────────────┘
                     ▼
              Xem trước → Xác nhận rõ ràng → Sản xuất
                     ▼
        剪辑单.md → Render xuất thành phẩm (đoạn video / ảnh tĩnh khung đầu + lồng tiếng)
```

Năm tài liệu sáng tác cốt lõi mặc định được lưu trong thư mục `剧集/<EP>/`:

1. `剧本.md` (Kịch bản)
2. `视觉设定.md` (Thiết lập hình ảnh)
3. `分镜.md` (Storyboard)
4. `图片提示词.md` (Prompt ảnh)
5. `视频提示词.md` (Prompt video)

Mỗi lần chỉ tạo tài liệu tương ứng với công đoạn đang làm, không tạo sẵn hàng loạt file trống. Khi tách phân cảnh, mục thiết lập và cảnh quay, Agent sẽ tự động chia lô viết trọn một tập, giữa chừng không cần bạn lặp lại "tiếp tục", và cũng không nhồi thêm các file JSON index, bảng bao phủ, bảng duyệt hay tóm tắt bàn giao thừa thãi vào thư mục dự án.

> Các ví dụ dưới đây thống nhất dùng tên skill trung lập với nền tảng (như `short-drama-write`); khi gọi thực tế chỉ cần thêm tiền tố tương ứng với Agent đang dùng (Claude Code và Antigravity viết là `/short-drama-write`, Codex viết là `$short-drama-write`, các môi trường hỗ trợ chuẩn Agent Skill khác gọi thẳng tên skill hoặc kích hoạt bằng ngôn ngữ tự nhiên).

## 0. Phân tích nguyên tác, phân tích đối chiếu & phát triển câu chuyện (tùy chọn)

Chỉ dùng `short-drama-novel-analyze` khi trong tay có nguyên tác dài kỳ cần đánh giá trước cách chuyển thể; chỉ dùng `short-drama-develop` khi cần hệ thống hóa điểm hút chính toàn phim, bảng thiết lập bắt buộc giữ lại từ nguyên tác hoặc đề cương phân tập. Nếu đã có ý tưởng một tập, tóm tắt truyện hoặc kịch bản sẵn thì bắt đầu thẳng từ viết kịch bản, không cần quay lại làm bù hai bước này cho đủ quy trình.

Khi có bộ phim chuẩn muốn học hỏi, hãy dùng `short-drama-breakdown` đo ra các số liệu nhịp độ khách quan trước (thời lượng một tập, thời lượng trung bình mỗi cảnh, tỷ lệ có tiếng, tập đầu dài bao nhiêu, cuối tập giữ hook thế nào), rồi chuyển sang bước phát triển câu chuyện để chốt chuẩn nhịp độ cho phim của mình:

```text
Dùng short-drama-breakdown phân tích 9 bộ motion comic chuẩn trong 输入/对标/ xem tôi nên học gì
```

Phim gốc tham chiếu và bản chép lời thoại chỉ để trong thư mục cục bộ `输入/对标/`; file nội bộ `项目开发/对标拆解.md` có thể ghi tên phim tham chiếu để người sáng tác tự đối chiếu, nhưng tuyệt đối không được chép lời thoại gốc, và khi chuyển sang kịch bản gốc, prompt hay tài liệu công khai thì càng không được mang tên phim gốc, tên nhân vật, câu thoại nguyên văn hay tình tiết độc quyền sang. Nếu có video tham chiếu tự sở hữu hoặc đã được cấp phép, bạn cũng có thể dùng `short-drama-breakdown` để dịch ngược thẳng video thành `《剧本.md》` chuẩn (và khôi phục tiếp đủ bộ 5 tài liệu nếu cần). Sau khi viết xong kịch bản, storyboard hoặc dựng xong thành phẩm, vẫn có thể dùng lại nó đo bản nháp hoặc thành phẩm của mình theo cùng bộ chỉ số để xem đã bù đắp được khoảng cách nhịp độ chưa.

## 1. Khởi tạo (theo nhu cầu)

Khi cần cấu hình thống nhất ngôn ngữ dự án, tỷ lệ khung hình, thời lượng mục tiêu mỗi tập hoặc mô hình tạo media:

```text
Dùng short-drama khởi tạo một dự án motion comic dọc thể loại đô thị nghịch tập, 9:16
```

Khởi tạo chỉ chốt cấu hình dự án, không viết thẳng câu chuyện. Hình thái sản xuất (motion comic động hay tĩnh) và định tông hình ảnh (Lookdev) chọn dùng theo nhu cầu; không làm Lookdev vẫn viết prompt và chia storyboard bình thường.

## 2. Viết `剧本.md` (Kịch bản)

```text
Dùng short-drama-write viết xong EP001: anh giao hàng bị quản lý sỉ nhục ở nhà hàng sang trọng, liền lộ thân phận chủ tịch hội đồng quản trị tập đoàn
```

Khi viết trọn một tập sẽ hoàn thành một mạch: làm thông suốt nhân quả và xung đột kịch trước, rồi viết tiêu đề cảnh, hành động, đối thoại, thoại ngoài hình (OS) và hiệu ứng âm thanh then chốt vào duy nhất file `剧本.md`, không tách riêng thẻ cảnh, bảng nhịp hay bảng thu âm thoại. Mỗi cảnh trong kịch bản đều phải tạo ra sự thay đổi nhìn thấy được về chênh lệch thông tin, địa vị nhân vật, quan hệ, cảm xúc hoặc tình thế để tiện quay/dựng thành hình ảnh.

## 3. Viết `视觉设定.md` (Thiết lập hình ảnh)

```text
Dùng short-drama-assets tách xong nhân vật, tạo hình, địa điểm, đạo cụ và trạng thái tập này từ EP001
```

Trọng tâm là ghi lại các thiết lập ngoại hình cần giữ nhất quán xuyên suốt các cảnh. Trước hết phân biệt xem có phải cùng một người, cùng một nơi hay cùng một món đồ không, rồi mới quyết định tái sử dụng trực tiếp, tạo mục mới hay ghi thành thay trang phục/thay đổi trạng thái: thay quần áo, bị thương, đổi thời tiết/thời điểm trong ngày, đóng/mở cửa sổ hay thay đổi trạng thái cầm nắm được ghi là tạo hình mới hoặc trạng thái mới của cùng một mục; tư thế đứng, ánh mắt và di chuyển nhất thời trong một cảnh đơn lẻ để lại cho storyboard, không viết vào thiết lập hình ảnh và cũng không lập thêm sổ theo dõi xuất hiện thừa thãi. Các chi tiết ngoại hình cần khóa cứng xuyên cảnh sẽ được gắn "khóa liên cảnh" (连戏锁) và "từ khóa cố định" (锁定词) có thể dán thẳng vào prompt.

## 4. Viết `图片提示词.md` (Prompt ảnh)

```text
Dùng short-drama-image-prompts viết prompt ảnh có thể sao chép ngay cho nhân vật, địa điểm và đạo cụ then chốt của EP001
```

Mỗi mục ghi rõ công dụng, đặc điểm ngoại hình cố định, tạo hình hoặc trạng thái hiện tại, góc nhìn bố cục, ánh sáng chất liệu và các mục loại trừ trên hình ảnh, sau đó đưa ra một đoạn nội dung prompt sao chép dùng ngay. Prompt ảnh và storyboard không chặn tiến độ của nhau: hễ `视觉设定.md` đã chốt xong thì hai khâu này có thể chạy song song.

## 5. Viết `分镜.md` (Storyboard)

```text
Dùng short-drama-storyboard hoàn thành storyboard chính thức và prompt khung hình đầu từng cảnh cho EP001
```

Trước tiên đối chiếu xem mỗi đoạn nội dung trong kịch bản được quay bằng những cảnh nào, rồi viết từng cảnh rõ ràng: mục đích cảnh quay, phân cảnh nguồn, cỡ cảnh & góc máy, thời lượng, không gian bối cảnh & thiết lập xuất hiện, "Điểm đầu → Hành động → Điểm cuối", sắp xếp đối thoại/âm thanh, và viết ngay dưới cảnh đó "Prompt khung hình đầu" (bổ sung "Prompt khung hình cuối" khi cần khóa hình ảnh kết thúc). Chỉ những cảnh đinh thực sự có nhiều phương án quay mỗi kiểu hay một vẻ mới liệt kê nhiều phương án điều phối để chọn; các cảnh thông thường xuất thẳng bản storyboard hoàn chỉnh.

Sau khi chốt prompt khung hình đầu, đối chiếu với khung hình để điền đủ các trường liên kết: trường bắt buộc "Thiết lập xuất hiện" (出场设定) liệt kê các nhân vật, bối cảnh và đạo cụ cần nhận diện ngoại hình, trạng thái tạo hình hoặc bố cục không gian trong khung hình này; trường tùy chọn "Mục prompt ảnh" (图片提示词项) điền mã `IMG-...` tương ứng khi có liên kết ảnh thiết lập (nếu không liên kết có thể bỏ qua hoặc ghi `无`); trường "Ảnh tham chiếu đầu vào" (输入参考图) có thể ghi gọn `无` (tương thích `无（文生视频）`) nếu đi theo hướng text-to-video, còn khi gắn ảnh thì dùng `REF-...` để liên kết ảnh thật đã có trong dự án, hoặc dùng `PLAN-...` để ghi lại ảnh tham chiếu dự kiến tự gắn thủ công trong công cụ tạo ảnh/video bên ngoài — mỗi ảnh đều phải ghi rõ `用途` (Công dụng) theo 10 công dụng cố định (`外貌`, `主体`, `造型状态`, `空间布局`, `构图`, `尺度`, `效果`, `起始帧`, `结束帧`, `风格`).

## 6. Viết `视频提示词.md` (Prompt video)

```text
Dùng short-drama-video-prompts viết storyboard từng cảnh của EP001 thành prompt video có thể sao chép ngay
```

Mỗi mục xuất phát từ khung hình mở đầu của cảnh đó, viết "Điểm đầu → Hành động → Điểm cuối" trong storyboard thành quá trình chuyển động cụ thể: nguyên nhân động tác, tiếp xúc cơ thể, vị trí dừng, phản ứng nhân vật, quỹ đạo chuyển máy, điểm âm thanh và khung hình kết thúc rõ ràng. Diện mạo tĩnh đã được ảnh tham chiếu thật thể hiện rõ có thể rút gọn bớt; khi đã gắn "khung hình đầu" (起始帧) hoặc gắn ảnh tham chiếu "chủ thể" (主体) / "trạng thái tạo hình" (造型状态) của thiết lập tương ứng thì miễn dán từ khóa cố định tĩnh `LOCK-...` (các prompt text-to-video hoặc image-to-video chưa gắn nhóm ảnh tham chiếu này vẫn giữ nguyên văn từ khóa cố định). Hành động thu gọn trong điểm kết thúc của cảnh này, không quay lấn sang cảnh sau; khi cần quay nối tiếp sát ngay đoạn video trước đó thì gắn video thực tế đã tạo ở đoạn trước hoặc ảnh cắt khung hình cuối theo đúng interface của mô hình mục tiêu. Khi các cảnh ngắn liền kề cùng bối cảnh cần gộp vào một lần tạo video, có thể giữ nguyên từng `MOTION-...` riêng lẻ và bổ sung nhóm tạo gộp nhiều cảnh `GROUP-...` ở cuối tài liệu; khi cần trải nhạc nền xuyên suốt nhiều cảnh, có thể mở riêng một mục nhạc nền ngay trong cùng tài liệu này (lời bài hát chỉ dùng văn bản do người sáng tác cung cấp hoặc đã xác nhận). Nếu làm motion comic tĩnh kiểu "chuyển khung hình đầu + lồng tiếng", bước này bỏ qua luôn, cầm khung hình đầu của storyboard và prompt ảnh đi xem trước xuất ảnh rồi sang bước 8 ghép thành phẩm.

## 7. Sản xuất: Xem trước rồi mới xác nhận rõ ràng

```text
Dùng short-drama-produce xem trước lô tác vụ ảnh/video này của EP001; đợi tôi xác nhận rồi mới thực thi
```

Mỗi lần gọi API tạo ảnh, video, lồng tiếng hoặc nhạc nền đều đi theo 4 bước:

1. Từ tài liệu prompt hiện tại tạo ra các tác vụ có phạm vi rõ ràng (hỗ trợ cả cảnh đơn và nhóm tạo gộp `GROUP-*`), sản phẩm mặc định lưu vào `剧集/<EP>/制作成果/`;
2. Chạy `prepare` trước (cả lô dùng `prepare-batch`) để liệt kê chính xác số lượng lần này, nội dung prompt, ảnh tham chiếu, thông số, đường dẫn đầu ra và API tạo media;
3. Bạn kiểm tra bảng xem trước không có sai sót rồi xác nhận rõ ràng;
4. Chạy `run` (cả lô dùng `run-batch`, nếu gián đoạn có thể chạy tiếp từ điểm dừng) để chính thức gọi API bên ngoài.

Hễ có sửa prompt, ảnh tham chiếu, thông số hoặc đường dẫn đầu ra, hoặc chuẩn bị chạy lại sau khi lỗi, hệ thống đều hiển thị lại bản xem trước để bạn xác nhận. Trạng thái tác vụ và nhật ký đối chiếu lưu ngầm chỉ dùng để chống trừ tiền trùng và tra soát, không bị trộn vào tài liệu sáng tác của bạn.

## 8. Dựng phim thành phẩm

```text
Dùng short-drama-edit dựng các cảnh đã sản xuất của EP001 thành phim hoàn chỉnh
```

Motion comic động chọn điểm vào/điểm ra từ các đoạn video đã tạo để cắt ghép. Motion comic tĩnh ghép theo 4 bước:

1. Tạo ảnh khung hình đầu của từng cảnh, xem từng tấm để chọn bản ưng ý;
2. Dùng tính năng lồng tiếng (TTS) của `short-drama-produce` để tạo audio lời thoại từng câu theo `《剧本.md》`, cũng xem trước và xác nhận rồi mới tạo;
3. Viết `《剪辑单.md》`: mỗi cảnh một đoạn, `来源` điền `SHOT-...` cùng ảnh khung hình đầu của nó, xếp `时长` theo độ dài thực tế có tiếng của file lồng tiếng, ghi rõ `运镜`, `配音` và `字幕` đồng bộ, khi cần thì thêm `画面文字` và `音效`;
4. Chạy `check` kiểm tra danh sách dựng trước, đạt rồi thì dùng `render` để render xuất thành phẩm, cuối cùng chạy `verify` kiểm tra thông số hình/tiếng của thành phẩm.

Cách viết chi tiết, căn khớp âm-hình và dựng trộn động-tĩnh xem tại [Hướng dẫn dựng phim và ghép ảnh tĩnh](../skills/short-drama-edit/references/editing-guide.md) (khi cần dựng xen kẽ đoạn video và ảnh tĩnh, chỉ cần ghi rõ nguồn ảnh tĩnh đã chọn trong danh sách dựng).

## 9. Kiểm duyệt và Bàn giao (theo nhu cầu)

Chỉ gọi `short-drama-review` khi cần tổng kiểm tra toàn tập. Ý kiến kiểm duyệt ghi vào `审查/<EP>-审查.md`, chỉ rõ vị trí vấn đề theo đúng phân cảnh, mã cảnh quay và mã prompt; các lỗi nhỏ đã nhìn ra rõ ràng thì sửa thẳng vào bản gốc là được, sáng tác hằng ngày không cần bước nào cũng đi vòng thêm một lượt kiểm duyệt. Khi đóng gói bàn giao, chỉ đóng gói các tài liệu sáng tác và tư liệu thành phẩm bạn chỉ định, tự động loại bỏ file đầu vào nội bộ, khóa API và nhật ký tác vụ ngầm.

## Các điểm hay vướng

| Điểm vướng | Cách xử lý |
|---|---|
| Nhân vật motion comic từng tấm đều đẹp, nhưng mỗi cảnh lại không giống cùng một người | Quay lại `视觉设定.md` viết cụ thể "Đặc điểm ngoại hình" (外观特征) của nhân vật, khi cần thì thêm "Khóa liên cảnh" (连戏锁); trong storyboard tuy có thể tham chiếu cùng mã prompt `IMG-...` để đồng bộ cách viết, nhưng chỉ khi tác vụ tạo media thực sự truyền đúng ảnh tham chiếu thật tương ứng (như ảnh thiết lập nhân vật hoặc khung tham chiếu đã kiểm tra khớp góc) vào danh sách ảnh tham chiếu thì mô hình mới vẽ theo cùng một khuôn mặt |
| Hình ảnh 2D có phong cách vẽ đẹp nhưng thiếu trọng tâm kể chuyện | Tham khảo [Hướng dẫn bố cục khung hình khóa và thị giác motion comic](../skills/short-drama-storyboard/references/keyframe-craft.md), chốt trước chủ thể khung hình và điểm đầu tiên khán giả cần nhìn vào rồi mới thêm mô tả nét vẽ |
| Storyboard quay thiếu tình tiết kịch bản hoặc quay một động tác thành hai lần | Đối chiếu từng câu trong từng phân cảnh xem đối thoại, hành động, hiệu ứng âm thanh và chữ trên màn hình đã rơi vào cảnh nào, rồi tách cảnh, gộp cảnh hoặc sửa thẳng bản storyboard |
| Prompt khung hình đầu có viết một nhân vật nhưng mục thiết lập xuất hiện lại sót | Đối chiếu lại prompt khung hình đầu đã chốt để bổ sung đủ "Thiết lập xuất hiện" (出场设定); nếu nội dung prompt gọi tên bằng tiếng Anh/pinyin, nên bổ sung `提示词名称` (Tên trong prompt) cho nhân vật tương ứng trong `《视觉设定.md》` để dễ đối chiếu (`creator_markdown_check.py` sẽ kiểm tra cú pháp `提示词名称` và xuất cảnh báo mềm `WARNING` khi prompt đa ngôn ngữ bị thiếu mục, còn kiểm tra độ phủ nhân vật/tài sản xuyên tài liệu `SHT-26 · reviewed_invariant` sẽ do `short-drama-review` rà soát theo ngữ cảnh) |
| Đã chỉ định mô hình video mục tiêu nhưng lại nhận được prompt text-to-video | Chỉ định mô hình không có nghĩa là làm text-to-video. Hãy ghi mô hình vào `production_profile` của dự án trước, storyboard sẽ tự tìm ảnh thật trong dự án theo nhân vật, bối cảnh, đạo cụ và khung hình đầu trong cảnh để gắn thành `REF-...` kèm `用途`; ảnh nào chưa tạo tạm thời mặc định ghi thành kế hoạch gắn ảnh `PLAN-...`, vẫn xuất prompt image-to-video bình thường chứ không tự ý đổi sang text-to-video |
| Định tự tạo ảnh ở công cụ web ngoài, nhưng lại bị yêu cầu phải tạo ảnh tham chiếu cục bộ trước | Không bỏ ảnh vào dự án cục bộ vẫn xuất được prompt image-to-video: storyboard sẽ ghi ảnh tham chiếu cần gắn của mỗi cảnh thành `PLAN-...` (ghi rõ ứng với `IMG-...` nào hoặc khung hình đầu `SHOT-...` nào, `顺序` là thứ tự tải ảnh lên). Prompt video vẫn tạo bình thường, chỉ là những cảnh chưa có ảnh thật trong dự án thì không thể giao thẳng cho `short-drama-produce` cục bộ gọi API chạy được |
| Storyboard tự ý sửa kịch bản đã chốt | `来源` của mỗi cảnh bắt buộc phải ứng với phân cảnh thật trong `《剧本.md》`, mỗi cảnh trong kịch bản hoặc phải có cảnh quay tương ứng, hoặc phải liệt kê vào mục "Phân cảnh chưa quay" (未拍场次) của `《分镜.md》` kèm lý do — hai mục này được `creator_markdown_check.py` kiểm tra xác định; còn việc lời thoại nhân vật trong prompt có tự ý sửa hoặc thiếu truy nguyên về kịch bản gốc hay không (`VID-25 · reviewed_invariant`) do `short-drama-review` rà soát theo ngữ cảnh |
| Khung hình đầu đã vẽ luôn kết quả sau khi hành động kết thúc | "Prompt khung hình đầu" chỉ vẽ trạng thái ngay khoảnh khắc mở đầu cảnh quay; quá trình động tác ở giữa và khung hình kết thúc để lại cho prompt video |
| Lẫn lộn prompt tiếng Trung và tiếng Anh | Prompt ảnh và khung hình đầu storyboard theo `format.prompt_language` trong cấu hình dự án; prompt video ưu tiên theo `video_prompt_language` của mô hình mục tiêu; ngôn ngữ lời thoại nhân vật nói ra vẫn lấy theo kịch bản |
| Làm motion comic tĩnh mà vẫn viết thừa một bản prompt video | Motion comic tĩnh chỉ cần chuyển khung hình đầu cộng lồng tiếng là xem trước xuất ảnh và dựng ghép thành phẩm được ngay, không cần cố viết thêm prompt video cho đủ 5 file |
| Sắp gọi API tạo media, thấy lo sợ chạy nhầm bị trừ tiền oan | Dùng `short-drama-produce` chạy xem trước (preview) trước, kiểm tra kỹ số lượng chính xác, nội dung prompt, ảnh tham chiếu, thông số, đường dẫn đầu ra và API tạo media lần này rồi mới chốt xác nhận |

## Khi nào dừng lại

Khi phối hợp sáng tác hằng ngày, Agent chỉ dừng lại chờ bạn phản hồi trong 3 trường hợp: đã viết xong bước bạn giao; gặp vấn đề thiếu thiết lập then chốt hoặc các lựa chọn khác nhau sẽ làm đổi mạnh hướng đi cốt truyện/hình ảnh cần bạn chốt; chuẩn bị gọi API trả phí bên ngoài để tạo tư liệu cần bạn xác nhận bản xem trước. Toàn bộ các lượt tách phân cảnh, tách storyboard còn lại đều sẽ được viết liền mạch một lèo, cuối cùng tổng hợp lại cho bạn những nội dung đã hoàn thành, các quyết định sáng tác then chốt, những việc chờ bạn chốt và gợi ý bước tiếp theo.

## Liên quan

- Trang chủ dự án: <https://zenstory.ai/zh/drama-skills>
- Mẫu prompt bảng 3 góc nhìn: <https://zenstory.ai/zh/drama-skills/character-turnaround-prompt>
- Cách viết prompt video Seedance: <https://zenstory.ai/zh/drama-skills/seedance-prompts>
- Cách viết kịch bản storyboard: <https://zenstory.ai/zh/drama-skills/script-to-storyboard>
