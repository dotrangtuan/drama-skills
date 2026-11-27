# Mẫu định dạng kịch bản phim ngắn: Cách chia phân cảnh, hành động và đối thoại

Một dự án hãy chọn cố định một định dạng kịch bản trước, sau đó đánh dấu số tập và phân cảnh theo cùng một cách viết, tách hành động nhìn thấy được thành đoạn riêng, mỗi câu đối thoại đều ghi rõ người nói; hiệu ứng âm thanh, chữ trên màn hình và ghi chú liên cảnh chỉ thêm khi khâu sản xuất bắt buộc phải biết. Dưới đây cung cấp bộ khung Markdown có thể sao chép và một đoạn ví dụ gốc, đồng thời giải thích cần đối chiếu gì với bản gốc sau khi dùng AI sắp xếp lại bản thảo cũ.

## Chốt định dạng trước, rồi mới điền tên tập và phân cảnh

Cùng một dự án chỉ giữ lại một bản kịch bản có thể chỉnh sửa làm bản chốt cốt truyện duy nhất của toàn phim. Storyboard, prompt và danh sách sản xuất đều lấy trực tiếp theo nó, không tự ý sửa cốt truyện ở các công đoạn sau. Định dạng Markdown dùng trong repo này gồm 5 loại dòng:

| Dòng | Ví dụ | Vai trò |
|---|---|---|
| Tiêu đề tập | `# EP001 【Tên tập】` | ID tập ổn định, khi đổi tên tập thì ID không đổi |
| Tiêu đề phân cảnh | `## EP001-SC001 内 · 社区服务台 · 傍晚` (Trong · Quầy dịch vụ cộng đồng · Chiều tối) | ID phân cảnh, nội cảnh hoặc ngoại cảnh, địa điểm, và thời điểm hữu ích cho việc quay |
| Hành động | `Lâm Dao đẩy lại phiếu biên nhận qua cửa sổ quầy.` | Hành vi khán giả nhìn thấy được, diễn viên diễn ra được |
| Đối thoại | `Lâm Dao: Tôi đã nộp trước năm giờ.` | Tên nhân vật ở trước, lời thoại ở sau, người nói luôn rõ ràng |
| Thẻ sản xuất | `[画面文字] Thời gian ghi nhận: 16:52` | Chỉ ghi chữ trên màn hình khán giả bắt buộc phải đọc rõ hoặc thông tin bắt buộc cho sản xuất |

Bộ khung trống có thể sao chép; các dòng thẻ chọn dùng theo nhu cầu, không bắt buộc điền hết:

```md
# EP001 【Tên tập】

## EP001-SC001 内 · Địa điểm · Thời gian/Thời tiết

（Hành động nhìn thấy được, diễn ra được）

Tên nhân vật（Gợi ý diễn xuất tùy chọn）：Lời thoại

[OS] Tên nhân vật：Lời thoại của người nói ngoài khung hình trong cùng phân cảnh

[VO] Tên nhân vật：Âm thanh chủ quan hoặc lời dẫn chuyện không có mặt tại hiện trường

[SFX] Âm thanh làm thay đổi sự chú ý, hành động hoặc thông tin cốt truyện

[画面文字] Vị trí hiển thị：Chữ chính xác khán giả bắt buộc phải đọc rõ

[连续性] Trạng thái đã thiết lập ở trước, phía sau dễ bị sót

[转场] Chuyển cảnh có vai trò tự sự
```

Không gian trong tiêu đề phân cảnh ghi `内` (Nội), `外` (Ngoại) hoặc `内外` (Nội ngoại); thời gian và thời tiết chỉ ghi khi ảnh hưởng đến hành động, diễn xuất hoặc tính liên cảnh xuyên phân cảnh. Cỡ cảnh, chuyển động máy quay, tiêu cự và thông số tạo video không viết vào kịch bản truyện; cách quay từng cảnh xem riêng tại [Cách viết kịch bản storyboard](short-drama-storyboard-script-template.md). Mã phân cảnh ổn định và tiêu đề thống nhất giúp storyboard phía sau dễ tham chiếu đối ứng, chứ bản thân chúng không quyết định cảnh này viết hay hay dở.

## Tách riêng hành động nhìn thấy được và lời thoại nhân vật

Đoạn hành động viết những việc đang diễn ra, diễn được hoặc nhìn thấy được; hễ trọng tâm hành động, thông tin cốt truyện hoặc vị trí đứng của nhân vật thay đổi thì xuống đoạn mới. Đối thoại viết thành `Tên nhân vật（Gợi ý tùy chọn）：Lời thoại`. Gợi ý trong ngoặc chỉ viết lựa chọn hành động cụ thể mà diễn viên làm được (ví dụ hạ thấp giọng kẻo người ngoài cửa nghe thấy), đừng chất đống các từ cảm xúc trừu tượng như phẫn nộ, bi thương, kích động.

| Cách viết cũ | Cách viết gợi ý | Lý do |
|---|---|---|
| `Thứ trong ngăn kéo: một tờ biên nhận.` | `Ngăn kéo hé mở, lộ ra một tờ biên nhận.` | Cụm từ đầu dòng kèm dấu hai chấm dễ bị hiểu nhầm thành lời thoại nhân vật |
| `Cô ấy căng thẳng nhìn quầy.` | `Cô ấy ép tờ biên nhận vào lòng bàn tay, ngón tay khựng lại ở chỗ ký tên.` | Dùng hành động nhìn thấy được để diễn ra cảm xúc |
| `Nhân viên: (Thở dài) Cô đợi chút đã.` | `Nhân viên (cất bản sao lại vào bìa hồ sơ): Cô đợi chút đã.` | Gợi ý trong ngoặc đưa ra hành động cụ thể gắn với cục diện hiện tại |

Đối thoại có căng thẳng hay không phụ thuộc vào mục đích của người nói, quan hệ nhân vật, ẩn ý (subtext) và màn đối đầu này làm thay đổi điều gì; mục tiêu phân cảnh và con bài của đối thủ phải chốt ở giai đoạn lên ý tưởng, định dạng kịch bản chỉ phụ trách viết rõ ràng cốt truyện đã chốt.

## Thẻ sản xuất chỉ đánh dấu thông tin bắt buộc

Trong định dạng Markdown của repo này, cách dùng của 6 thẻ sản xuất như sau:

| Thẻ | Dùng cho | Không dùng để |
|---|---|---|
| `[OS]` | Đối thoại của người nói ngoài khung hình trong cùng một phân cảnh | Thay thế tên họ rõ ràng của người nói |
| `[VO]` | Tiếng lòng chủ quan hoặc lời dẫn chuyện không có mặt tại hiện trường | Lười biếng thay thế cho hành động nhìn thấy được vốn phải quay thành hình |
| `[SFX]` | Âm thanh làm thay đổi sự chú ý, hành động của nhân vật hoặc thông tin cốt truyện | Liệt kê toàn bộ âm nền môi trường không quan trọng |
| `[画面文字]` | Vị trí hiển thị khán giả bắt buộc đọc rõ (như màn hình điện thoại, phiếu biên nhận) và chữ chính xác | Lặp lại mô tả ngoại hình đạo cụ thông thường |
| `[连续性]` | Trạng thái phía sau dễ sót và ảnh hưởng đến mạch truyện liền lạc | Chép lại toàn bộ bộ thiết lập nhân vật |
| `[转场]` | Nối chuyển cảnh có dụng ý tự sự rõ ràng | Viết trước thành danh sách dựng hậu kỳ hoàn chỉnh |

Một số đội ngũ quen dùng định dạng bản thảo sản xuất tại trường quay kiểu khác: đầu dòng `△` viết môi trường hoặc cảnh trống, `▲` viết hành động nhân vật, `OS` sau tên nhân vật thường dùng để chỉ độc thoại nội tâm. Cùng một ký hiệu `OS`, trong định dạng trường quay đó là độc thoại nội tâm, còn trong định dạng Markdown ở trên lại là đối thoại ngoài khung hình. Cả hai bộ đều dùng được, trước khi mở bản thảo hãy chốt dự án dùng bộ nào, đừng trộn lẫn trong cùng một kịch bản; cũng không cần coi bất kỳ bộ nào là chuẩn duy nhất của toàn ngành.

## Ví dụ gốc: Đối chiếu lại thời gian đăng ký tại quầy dịch vụ

Dưới đây là một đoạn hư cấu viết để minh họa định dạng, chưa từng quay:

```md
# EP001 【Đối chiếu biên nhận】

## EP001-SC001 内 · Quầy dịch vụ cộng đồng · Chiều tối

Lâm Dao đặt mạnh tờ biên nhận viết tay lên mặt quầy cửa sổ, ngón trỏ chỉ chặt vào dòng "18:10" viết ở góc trên bên phải.

Lâm Dao: Nhìn cho kỹ, tôi nộp hồ sơ trước năm giờ, anh lại ghi cho tôi thành sáu giờ mười, cố tình gài tôi quá hạn đúng không?

[OS] Đồng nghiệp ngoài hành lang: Đừng cãi nữa, tờ biên nhận in từ hệ thống backend vừa chạy ra kìa.

Nhân viên quay người xé tờ biên nhận giấy nhiệt từ máy in, liếc qua một cái rồi đưa về phía Lâm Dao.

[画面文字] Dòng đầu biên nhận in máy: Thời gian nộp 16:52

[画面文字] Dòng hai biên nhận in máy: Thời gian in bù 18:10

Nhân viên nhét tờ biên nhận in máy vào tay Lâm Dao.

[连续性] Tay phải Lâm Dao nắm chặt tờ biên nhận in máy; tờ biên nhận viết tay kia vẫn trải trên mặt quầy cửa sổ.
```

Tiêu đề phân cảnh nêu rõ lúc nào ở đâu, dòng hành động viết hành vi nhìn thấy được, tên nhân vật khóa chặt người nói; thoại ngoài khung hình và chữ trên màn hình chỉ xuất hiện khi đẩy cốt truyện, dòng cuối cùng ghi rõ sau khi bàn giao thì hai tờ biên nhận mỗi tờ nằm ở đâu. Phía sau khi làm storyboard nếu muốn sửa các chi tiết cốt truyện này thì quay lại kịch bản sửa trước, đừng lén sửa trong storyboard hay prompt.

## Đối chiếu lại bản gốc để rà soát sau khi dùng AI sắp xếp kịch bản cũ

Đưa bản gốc, hướng dẫn định dạng đã chọn và danh sách nhân vật cho AI cùng lúc, chỉ yêu cầu nó làm công việc dàn trang và sắp xếp cấu trúc: đánh dấu tên tập và tiêu đề phân cảnh, tách đoạn hành động với dòng đối thoại, bổ sung các thẻ sản xuất bắt buộc theo quy tắc. Những chỗ định dạng chưa nói rõ, người nói không rõ ràng hoặc nguyên văn có chỗ hiểu đa nghĩa thì bảo nó đánh dấu là chờ xác nhận, đừng đoán bừa.

Khi rà soát lại, đối chiếu với bản gốc tập trung kiểm tra 4 việc: người nói có bị gắn nhầm tên không; thứ tự trước sau của hành động và đối thoại có bị loạn không; có tự ý sửa miêu tả tâm lý của bản gốc thành thoại `[VO]` hay `[OS]` không; phân cảnh, thời gian và việc bàn giao đồ vật có bị viết thừa hoặc sót không. Sắp xếp định dạng xong, chính tác giả vẫn phải kiểm tra xem ý gốc có bị sai lệch không. Nhịp độ phân tập và thứ tự sự kiện chốt ở giai đoạn đề cương, bước này chỉ phụ trách đưa từng phân cảnh lên mặt giấy kịch bản thật rõ ràng.

## Làm thế nào với skill của repo này

Skill tương ứng là [short-drama-write](../skills/short-drama-write/SKILL.md), nó viết hoặc sắp xếp `剧集/EP001/剧本.md` theo định dạng Markdown của repo này, đồng thời cũng đọc trực tiếp được định dạng bản thảo trường quay ký hiệu tam giác đã nêu ở trên. Trong Claude Code hoặc Antigravity nhập `/short-drama-write`, trong Codex nhập `$short-drama-write`, khi sắp xếp bản thảo cũ có thể nói như sau:

> Sắp xếp bản gốc tôi đưa theo định dạng kịch bản Markdown của dự án này, chỉ sắp xếp lại tên tập và tiêu đề phân cảnh, hành động nhìn thấy được, đối thoại nhân vật và các thẻ sản xuất cần thiết. Làm chặt chẽ theo bản gốc và danh sách nhân vật, đừng tự ý thêm nhân vật, thêm cảnh diễn, sửa ý gốc lời thoại hay tự bổ sung việc giao nhận đạo cụ; những chỗ chưa chắc nghĩa OS/VO hoặc chưa rõ người nói thì liệt kê ra hỏi tôi, sắp xếp xong tiện tay liệt kê các điểm thay đổi để tôi đối chiếu.

## Câu hỏi thường gặp

**△ và ▲ có phải tiêu chuẩn ngành cố định của kịch bản phim ngắn không?**

Không phải. Chúng là quy ước định dạng bản thảo sản xuất tại trường quay mà một bộ phận đội ngũ hay dùng, định dạng Markdown của repo này không dùng bộ ký hiệu đó. Trước khi mở bản thảo chọn cố định một bộ định dạng rồi viết theo đúng quy tắc ký hiệu đó đến cùng là được.

**OS và VO trong kịch bản khác nhau thế nào?**

Tùy vào bộ định dạng mà dự án áp dụng. Trong định dạng Markdown của repo này, `[OS]` là đối thoại của người nói ngoài khung hình trong cùng một phân cảnh, `[VO]` là tiếng lòng chủ quan hoặc lời dẫn chuyện không có mặt tại hiện trường; còn định dạng trường quay ký hiệu tam giác thường coi `OS` sau tên nhân vật là độc thoại nội tâm. Đầu dự án ghi rõ dùng bộ nào là được, đừng trộn lẫn hai định nghĩa trong cùng một phân cảnh.

**Trong kịch bản có cần viết cỡ cảnh, đẩy/kéo/lia/di chuyển và tiêu cự không?**

Định dạng kịch bản của repo này để ngôn ngữ ống kính cho giai đoạn storyboard, kịch bản chỉ quản phần chia phân cảnh, hành động nhìn thấy được, đối thoại nhân vật và các gợi ý sản xuất cần thiết. Nếu đội ngũ quen kèm gợi ý góc máy trong kịch bản thì cứ thống nhất rõ trước trong quy ước dự án.

**AI có thể chuyển đổi thẳng kịch bản cũ sang định dạng mới không?**

Có thể cho AI xuất trước một bản sắp xếp định dạng, nhưng nhất định phải giữ lại bản gốc để đối chiếu từng mục. Người nói, thứ tự hành động, chữ nghĩa lời thoại, thời gian và hướng đi của đạo cụ đều có thể bị sai lệch khi chuyển đổi; chỗ nào chưa chắc chắn thì do tác giả chốt, đừng để mô hình tự suy diễn bù vào.

## Liên quan

- Bài viết gốc trên website (kèm thêm ví dụ và hướng dẫn liên quan): <https://zenstory.ai/zh/drama-skills/vertical-drama-script-format>
- [Định dạng kịch bản Markdown, thẻ và quy tắc sắp xếp](../skills/short-drama-write/references/screenplay-format.md)
- [Định dạng bản thảo trường quay ký hiệu tam giác và cách dùng OS](../skills/short-drama-write/references/production-format-dialect.md)
- Địa chỉ repo: <https://github.com/zenstory-ai/drama-skills>
