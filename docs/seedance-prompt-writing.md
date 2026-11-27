# Cách viết prompt Seedance: Quy trình 3 bước Điểm đầu, Thứ tự hành động, Điểm cuối

Prompt Seedance viết khung hình tĩnh mở đầu trước, sau đó viết rõ hành động theo trình tự trước sau và khung hình kết thúc, ghi chú máy quay di chuyển thế nào và âm thanh vang lên vào khoảnh khắc nào. Cách viết tạo gộp nhiều cảnh trên Seedance 2.5 của Drama Skills dùng các khoảng giây nguyên liên tiếp; tài liệu hướng dẫn chính thức cũng hỗ trợ chia đoạn theo số thứ tự cảnh quay. Cách viết trên Seedance 2.0 dùng trình tự hành động trước sau kèm số thứ tự cảnh quay (tài liệu chính thức nêu rõ việc hỗ trợ mã thời gian chính xác chưa ổn định). Phương án prompt, quan hệ tương ứng ảnh tham chiếu và thành phẩm video tạo ra thực tế cần kiểm tra tách biệt, đừng trông mong chỉ viết thêm mã thời gian, ép số chữ hay thêm một câu "không phụ đề" là đảm bảo ra phim chuẩn ngay trong một lần.

## Prompt Seedance cần viết những mục nào? Bảng kiểm 7 mục

Dưới đây tổng hợp theo cách viết prompt hành động của Drama Skills thành bảng tự kiểm 7 mục, giúp bạn viết cụ thể các nội dung đã chốt ở storyboard; câu ví dụ trong bảng chỉ minh họa cách viết, sau khi tạo vẫn cần xem thành phẩm để kiểm tra hiệu quả.

| Hạng mục | Cách viết |
|---|---|
| Khung hình đầu | Trọng tâm: tư thế nhân vật, hướng quay, vị trí hai tay và vật cầm trên tay. VD: Cô ấy ngồi trên ghế bên cửa sổ, tay trái cầm nửa ly trà nguội. Hậu quả nếu thiếu: mô hình tự chọn bừa trạng thái mở đầu, không nối được với cảnh trước. |
| Thứ tự hành động | Trọng tâm: nguyên nhân hành động, chủ thể, hướng và tiếp xúc cơ thể. VD: Nghe thấy tiếng gõ cửa, cô đặt ly trà xuống trước rồi mới đứng dậy khỏi ghế. Hậu quả nếu thiếu: vài động tác dồn chung vào cùng một giây, thứ tự trước sau loạn hết. |
| Điểm dừng hành động | Trọng tâm: dừng ở điểm tiếp xúc hoặc vị trí tham chiếu nào. VD: Đáy ly chạm mặt bàn, các ngón tay buông ra; người cuối cùng dừng trước cửa. Hậu quả nếu thiếu: chỉ viết "đi về phía trước" mà không viết dừng ở đâu. Không cần cảnh nào cũng gượng ép bịa số đo góc độ hay từng centimet. |
| Biến đổi đồng bộ | Trọng tâm: chỉ viết "cùng lúc đó" cho những biến đổi thực sự xảy ra đồng thời và không đá nhau. VD: Cùng lúc cô đặt ly, rèm cửa bị gió thổi bay lên một góc. Hậu quả nếu thiếu: hình ảnh đáng lẽ đồng bộ bị rời rạc; nếu không có động tác đồng bộ thì bỏ qua luôn, đừng cố nhét thêm cơn gió hay người qua đường cho đủ bảng. |
| Khung hình kết thúc | Trọng tâm: vị trí đứng cuối cùng, tư thế, hướng nhìn, hai tay và vị trí đồ vật. VD: Cô đứng trước cửa, hai tay trống không, ly trà vẫn nằm trên bàn. Hậu quả nếu thiếu: đoạn kết bị lệch, không nối sang cảnh sau được. |
| Chuyển máy | Trọng tâm: máy cố định, hoặc viết rõ lúc nào bắt đầu chạy, di chuyển về đâu, dừng ở cỡ cảnh nào. VD: Trung cảnh cố định, quay trọn vẹn cảnh đặt ly và đứng dậy. Hậu quả nếu thiếu: không viết rõ vị trí máy, mô hình tự rung lắc ống kính ngẫu nhiên. |
| Âm thanh | Trọng tâm: khi có lời thoại thì viết từng chữ theo trình tự âm thanh trước sau, ghi rõ ai mở lời vào lúc nào. VD: Sau khi đứng tới trước cửa, `{Cô nói bằng tiếng Trung: "Vậy tôi tự đi."}`. Cảnh không thoại ghi rõ âm nền môi trường hoặc yên tĩnh không tiếng. Hậu quả nếu thiếu: thoại bị đọc lặp, nuốt chữ hoặc lệch khẩu hình. |

Có thể áp dụng bộ khung phác thảo này khi cần: `Bắt đầu từ [Khung hình tĩnh mở đầu]; tiếp theo [Hành động và tiếp xúc theo thứ tự trước sau]; khi cần cùng lúc đó [Biến đổi đồng bộ không xung đột]; cuối cùng dừng ở [Khung hình kết thúc]. Máy quay [Bố cục cố định, hoặc quỹ đạo di chuyển và thời điểm bắt đầu/dừng]. Âm thanh [Lời thoại từng chữ, thứ tự hiệu ứng âm thanh hoặc âm nền môi trường].`

Trước khi sao chép sử dụng, hãy thay dấu ngoặc vuông bằng nội dung cụ thể của cảnh này và xóa các mệnh đề không dùng tới; đây chỉ là mẫu câu tham khảo cho phần nội dung chính, các trường đầy đủ của tài liệu lấy theo `视频提示词.md`.

## Cốt lõi của prompt video Seedance: Điểm đầu, Thứ tự hành động, Điểm cuối

Điểm đầu và điểm cuối đã được chốt ở giai đoạn storyboard, prompt video không sửa thiết lập đầu-cuối mà tập trung viết rõ phần chuyển động ở giữa: ai làm gì do nguyên nhân gì, và cuối cùng dừng ở đâu. Cách chốt đầu-cuối ở storyboard xem tại [Cách làm thẳng storyboard từ kịch bản có sẵn](https://zenstory.ai/zh/drama-skills/script-to-storyboard); cách viết khung hình tĩnh mở đầu xem tại [Prompt khung hình đầu](https://zenstory.ai/zh/glossary/dongjie-guanjianzhen).

### Điểm đầu: viết bằng trạng thái tĩnh ngay lúc này

Điểm đầu viết thành khung hình đứng yên ngay khoảnh khắc mở đầu cảnh quay — nếu viết "anh ta sắp đẩy cửa", thực chất bạn đã nhét hành động phía sau vào điểm đầu rồi. Chỉ viết những thứ bắt buộc phải làm rõ trước khi động tác bắt đầu: trọng tâm cơ thể và hướng quay, điểm rơi ánh mắt, tay nào đang cầm gì, và cách cửa, bàn hay người bên cạnh bao xa.

Nếu đã gắn ảnh khung hình đầu thật của chính cảnh này, và trong ảnh đã thể hiện rõ ngoại hình nhân vật cùng bố cục, phần nội dung prompt có thể lược bỏ mô tả ngoại hình lặp lại, chỉ giữ lại hai tay, vật cầm, điểm tiếp xúc và ánh mắt liên quan trực tiếp đến hành động của cảnh này. Nếu chỉ gắn ảnh tham chiếu ngoại hình nhân vật hoặc ảnh bối cảnh trống, những ảnh này không bằng bố cục mở đầu của cảnh này nên vị trí đứng và trạng thái hiện tại của nhân vật vẫn phải viết rõ. Với text-to-video không có ảnh tham chiếu thì gương mặt, trang phục, bài trí bối cảnh, bố cục và ánh sáng đều phải viết vào nội dung. Cách giữ ổn định cùng một khuôn mặt xuyên cảnh xem tại [Nhất quán nhân vật xuyên cảnh trong phim ngắn AI](https://zenstory.ai/zh/drama-skills/character-consistency).

### Hành động liên tục & diễn xuất: xâu chuỗi bằng tác nhân kích hoạt

Mỗi bước viết rõ ai, làm gì, về phía nào, chạm vào đâu, dừng ở trạng thái nào, rồi xâu chuỗi lại theo trình tự nhân quả trước sau: nghe thấy hoặc nhìn thấy gì trước, ánh mắt chuyển qua, việc trên tay khựng lại, rồi cơ thể mới chuyển động. Những từ như "từ từ, tự nhiên, đậm chất điện ảnh" không cho mô hình biết động tác đi hướng nào, đi bao xa; cảm xúc nhân vật phải quy về hơi thở, ánh mắt, khoảng ngừng hoặc tiểu tiết bàn tay — ví dụ thay vì viết "chờ đợi căng thẳng", hãy viết "ngón tay khựng lại trên mép ly, nhịp thở nông đi, ánh mắt hai lần liếc về phía cửa".

Mỗi cảnh cố gắng xoay quanh một biến đổi cốt lõi để tổ chức hành động và phản ứng; miễn là thứ tự trước sau rõ ràng thì viết vài bước hành động liền mạch cũng không sao, không ép cứng số lượng động tác. Nếu vài biến đổi không liên quan dồn chung vào một chỗ khiến khó nhìn rõ, hãy quay lại storyboard tách thành hai cảnh.

### Máy quay và âm thanh: vị trí máy phải có động cơ, âm thanh xếp thành một dòng thời gian

Máy quay hoặc cố định không nhúc nhích, hoặc chỉ đi một quỹ đạo có chủ đích rõ ràng: khởi động vào lúc nào, đẩy/kéo/lia/di chuyển về hướng nào, cuối cùng dừng ở cỡ cảnh gì. Khi Seedance tạo đồng thời cả hình và tiếng, hãy xếp đối thoại, thoại ngoài hình (OS) và hiệu ứng âm thanh trong cảnh này theo trình tự trước sau thành một dòng thời gian âm thanh rõ ràng; giữa các điểm có tiếng thì quay về âm nền môi trường hoặc trạng thái yên tĩnh đã ghi rõ.

### Điểm cuối: viết xong đối chiếu từng mục

Viết xong prompt, mang phần kết đi đối chiếu từng mục với "Điểm cuối" của storyboard: tư thế nhân vật, vị trí đứng, ánh mắt, hai tay, vật cầm trên tay. Khớp hết mới tính là bản chốt; thiếu mục nào bổ sung mục đó, nếu thực sự muốn sửa trạng thái kết thúc thì quay lại sửa storyboard trước rồi mới đồng bộ sang đây, không tự ý bày ra phương án khác trong prompt video.

Prompt viết đủ mới chỉ là phương án chữ đã đỡ được storyboard; sau khi tạo ra video, vẫn phải xem thành phẩm kiểm tra từng đoạn xem hành động ở giữa có mượt không, tay cầm đồ có chuẩn không, thoại có bị nuốt chữ không — chỉ nhìn ảnh chụp khung hình cuối cùng là không đủ.

## Seedance 2.5: Chọn giữa dòng thời gian và số thứ tự cảnh quay như thế nào

Theo [Hướng dẫn Volcano Engine 2.5](https://docs.volcengine.com/docs/ark/seedance-2-5-prompt-guide?lang=zh) được đối chiếu tính đến 30-09-2026, có thể dùng số thứ tự cảnh quay hoặc dòng thời gian để tổ chức tình tiết nhiều cảnh; mốc thời gian mô tả theo giây, nhét quá nhiều nội dung vào một đoạn dễ bị mất nhịp hoặc cắt gắt, viết quá ít lại dễ khiến mô hình tự bịa thêm diễn xuất.

Cấu hình tạo gộp nhiều cảnh bản 2.5 của Drama Skills dùng các khoảng giây nguyên liên tiếp, ví dụ `镜头 1 [0:00–0:05]：`. Đây là cách viết thống nhất của bộ công cụ: sau khi chốt tổng thời lượng, các đoạn nối đuôi nhau khít không chừa khoảng trống, điểm cuối đoạn cuối cùng khớp đúng tổng thời lượng; không phải mọi prompt 2.5 đều bắt buộc viết thế này, cảnh đơn ngắn chỉ cần viết thẳng theo trình tự hành động và từ kích hoạt là được.

- Đối chiếu số giây bắt đầu/kết thúc của từng đoạn, đừng viết kiểu "giữa trống 2 giây, cuối lố 2 giây, cộng lại vừa khít", hãy xếp các hành động, lời thoại và phản ứng cần diễn vào đúng khoảng giây của chúng.
- Một đoạn nhồi quá nhiều động tác dễ bị mất nhịp hoặc cắt gắt, viết ít quá mô hình lại dễ tự do phát huy; thấy độ giãn/dồn chưa ổn thì quay lại chỉnh phân đoạn hoặc độ dài cảnh.
- Dòng thời gian chỉ là kế hoạch sắp lịch, sau khi ra phim vẫn phải đối chiếu video thực tế xem điểm cắt có chuẩn không, thoại có bị đọc gấp hay nuốt âm cuối không, khung hình kết thúc có tới nơi chưa.
- Mỗi lần nhắc đến tư liệu tham chiếu đều ghi tiện công dụng của nó, như `Nhân vật @图片1`, `Tham khảo nhịp diễn xuất của @视频1`, số thứ tự ảnh và video đối chiếu theo đúng thứ tự tải lên thực tế của lần đó.
- Khi yêu cầu khắt khe về khung hình kết thúc, có thể làm thêm một ảnh khung hình cuối theo đúng điểm cuối của storyboard, khi gửi lệnh thì gắn hai ảnh đầu-cuối vào `first_frame` và `last_frame`; lưu ý động tác chuyển tiếp ở giữa vẫn phải xem thành phẩm để nghiệm thu.
- Khi sửa cục bộ đoạn phim, viết rõ "Giữ nguyên A, B, chỉ đổi C thành……"; khi quay nối tiếp video thì viết tiếp từ khoảnh khắc cuối cùng thực tế của video đầu vào, trước khi gửi nhớ kiểm tra lại xem file video gốc và ảnh khung cuối đã thực sự được gắn lên chưa.

Hướng dẫn chính thức cũng đã nhắc rằng việc viết "không phụ đề" không thể ngăn 100% chữ tự nhảy ra trên hình. Trong prompt vẫn giữ yêu cầu không phụ đề như bình thường, sau khi xuất phim vẫn phải kiểm tra bằng mắt thường xem ảnh tham chiếu và khung hình thành phẩm có bị dính chữ thừa hay không.

## Cách viết prompt video Seedance 2.0: Thứ tự hành động + Số thứ tự cảnh quay

Theo [Hướng dẫn Volcano Engine 2.0](https://docs.volcengine.com/docs/ark/seedance-2-0-prompt-guide?lang=zh) được đối chiếu tính đến 30-09-2026, tài liệu chính thức khuyến nghị viết "Cảnh 1, Cảnh 2" theo trình tự sự việc trước sau, và nêu rõ hỗ trợ mã thời gian chính xác chưa ổn định — không phải hoàn toàn không nhận timestamp, mà là không thể dùng timestamp để khóa cứng điểm cắt cảnh.

Cấu hình mô hình 2.0 của Drama Skills theo đó sử dụng "Thứ tự hành động trước sau + Số thứ tự cảnh quay", số giây trong storyboard chỉ dùng để ước lượng thời lượng nội bộ. Cảnh đơn không cần đánh số thứ tự; khi tạo gộp nhiều cảnh thì viết rõ từng cảnh ai, ở đâu, làm gì, máy quay thế nào. Ngôn ngữ nội dung prompt theo cấu hình mô hình đã chọn của dự án, ngôn ngữ lời thoại nhân vật nói ra theo kịch bản.

Bộ công cụ thống nhất đánh dấu đối thoại thành `{Nhân vật nói bằng tiếng Trung: "Lời thoại từng chữ"}`, hiệu ứng âm thanh thành `<Âm thanh>`, nhạc nền thành `(Âm nhạc)`; đây là cách đánh dấu thống nhất của bộ công cụ, không phải cách viết cố định duy nhất của hãng. Yêu cầu không phụ đề viết thẳng vào cuối nội dung chính, sau khi ra phim vẫn phải kiểm tra xem trên hình có bị lọt chữ rác hay phụ đề không.

Mỗi lần nhắc tới tư liệu tham chiếu đều ghi rõ công dụng, ví dụ `Nhân vật @图片1`. Khi muốn quay nối tiếp đoạn thành phẩm trước, viết rõ động tác nối tiếp và kiểm tra xem video thật đã tạo ở đoạn trước hoặc ảnh cắt khung hình cuối đã gắn đúng theo phương thức nối tiếp đang dùng chưa. Nếu yêu cầu cực kỳ khắt khe về mốc thời gian cắt cảnh, thà tách thành từng cảnh đơn tạo riêng rồi dựng còn hơn đánh cược vào điểm cắt của tạo gộp nhiều cảnh.

## Ví dụ prompt Seedance: Bản 2.5 và bản 2.0 của cùng một nhóm cảnh

Thiết lập: Xe buýt chuyến cuối vào bến, tài xế sắp tắt máy thì hàng ghế cuối vang lên tiếng điện thoại rung. Storyboard 2 cảnh tổng cộng 8 giây: Cảnh 1 tài xế ngoái đầu lại, 5 giây; Cảnh 2 điện thoại trên ghế trống, 3 giây. Text-to-video, không phụ đề.

Bản 2.5 có các đoạn thời gian nối đuôi nhau khít đến `0:08` khớp tổng thời lượng; text-to-video phải viết rõ ngoại hình và trang phục tài xế, lời thoại chỉ xuất hiện một lần trong dòng thời gian âm thanh:

> 镜头 1 [0:00–0:05]：Xe buýt chuyến cuối ban đêm dừng tại bến cuối, đèn trong khoang bật sáng trưng. Nam tài xế tầm bốn mươi tuổi mặc đồng phục công nhân màu xanh đậm ngồi ở ghế lái, tay phải nắm chìa khóa cắm trong ổ khóa, tay trái đặt trên vô lăng, ánh mắt nhìn ra kính chắn gió trước. Phía sau khoang xe vang lên tiếng rung, ánh mắt ông chuyển lên gương chiếu hậu trong xe trước; tiếp theo tay phải buông chìa khóa, thân trên xoay về phía sau bên phải của chính ông cho đến khi nhìn tới được hàng ghế cuối; cùng lúc đó, hộp đèn ở trạm chờ ngoài xe tắt phụt; cuối cùng ông giữ nguyên tư thế xoay nửa người, tay trái vẫn đặt trên vô lăng, nhìn về hàng ghế cuối rồi mở lời, khẩu hình khớp với lời thoại. Trung cận cảnh cố định, góc ngang tầm mắt từ phía cửa trước, giữ nguyên suốt không di chuyển để khán giả nhìn rõ bàn tay ông buông chìa khóa.
> 镜头 2 [0:05–0:08]：Ở hàng ghế cuối cùng của chính khoang xe đó, trên ghế trống có một chiếc điện thoại màn hình ngửa lên đang sáng, dịch chuyển nhẹ ngay giữa mặt ghế theo nhịp rung và vẫn nằm trên mặt ghế; sau đó tiếng rung dừng lại, màn hình vẫn sáng. Cận cảnh cố định, góc hơi chếch từ trên xuống mặt ghế.
> 声音时间线 (Dòng thời gian âm thanh)：Âm nền xuyên suốt là tiếng rền trầm của động cơ chạy không tải; trước khi tài xế quay đầu, phía sau khoang xe vang lên `<tiếng điện thoại rung>`; sau khi tài xế dừng hẳn tư thế: `{Tài xế nói bằng tiếng Trung: "Điện thoại của ai đấy?"}`; đầu cảnh 2 `<tiếng điện thoại rung>` vang lên thêm một lần, sau khi dừng lại quay về tiếng động cơ chạy không tải. Toàn bộ không phụ đề, không chữ đối thoại chèn lên hình.

Bản Seedance 2.0 chỉ sửa 2 chỗ: bỏ khoảng thời gian trong ngoặc vuông, đổi thành `镜头1：`、`镜头2：` (Cảnh 1:, Cảnh 2:); sau câu điểm đầu của Cảnh 1 bổ sung một câu "Giữ nguyên một nhịp ở đầu cảnh" (开头保持一拍). Phần mở đầu sau khi sửa như sau:

> 镜头1：Xe buýt chuyến cuối ban đêm dừng tại bến cuối, đèn trong khoang bật sáng trưng. …… ánh mắt nhìn ra kính chắn gió trước. Giữ nguyên một nhịp ở đầu cảnh. Phía sau khoang xe vang lên tiếng rung……

Phần còn lại giữ nguyên theo bản 2.5. Nội dung chính prompt 2.0 của bộ công cụ không viết timestamp, 5 giây và 3 giây chỉ dùng để ước lượng thời lượng nội bộ. Nếu yêu cầu rất chuẩn về điểm cắt cảnh, có thể tách 2 cảnh ra tạo riêng rồi ghép khi dựng; nhưng trước khi gửi tách cảnh đơn phải kiểm tra giới hạn thời lượng tối thiểu của API nền tảng (ví dụ cảnh con vốn chỉ chiếm 3 giây trong tạo gộp, nếu tách ra gửi riêng có thể thấp hơn số giây tối thiểu cho một lần tạo đơn của nền tảng nên cần chỉnh lại độ dài cảnh trước).

## Lỗi thường gặp ở prompt Seedance và cách sửa

- **Cả bài toàn tính từ sáo rỗng**: Đổi "từ từ, đậm chất điện ảnh" thành hướng di chuyển cụ thể, điểm chạm cơ thể và tư thế cuối cùng.
- **Mọi động tác dồn vào cùng một khoảnh khắc**: Xâu chuỗi theo thứ tự từ nguyên nhân động tác, chỉ dành "cùng lúc đó" cho những biến đổi đồng thời không đá nhau.
- **Lẫn tên file, số phiên bản, mã khóa vào nội dung chính**: Các ký hiệu nội bộ này rất dễ bị mô hình vẽ thành chữ lên hình; chỉ để ở cột ghi chú mục bên ngoài prompt, đừng dán vào phần nội dung sao chép.
- **Thoại nhét không vừa liền ép đọc nhanh hoặc xóa bớt chữ bừa bãi**: Quay lại storyboard kéo dài thời lượng cảnh hoặc tách thành 2 cảnh; nếu thực sự cần rút gọn thoại thì quay lại kịch bản sửa.
- **Text-to-video chỉ viết mỗi câu "giữ nguyên ngoại hình cũ"**: Text-to-video không gắn ảnh tham chiếu nên mô hình không biết "ngoại hình cũ" trông ra sao, phải viết rõ gương mặt, trang phục, bài trí bối cảnh và ánh sáng vào nội dung chính.

## Làm thế nào với Drama Skills

Sau khi cài skill của repo này (tương ứng [short-drama-video-prompts](../skills/short-drama-video-prompts/SKILL.md)): trong Claude Code hoặc Antigravity hãy nói: "Dùng `/short-drama-video-prompts` viết storyboard của EP001 thành từng prompt video một" (trong Codex viết là `$short-drama-video-prompts`); nếu chưa có storyboard thì dùng `short-drama-storyboard` trước. Khi trong cấu hình dự án chưa chốt mô hình mục tiêu, cứ nói thẳng "Viết theo Seedance 2.5", nó sẽ tự ghi vào cấu hình dự án qua `short-drama` rồi mới xuất bản thảo; khi ảnh tham chiếu chưa đủ, nó sẽ tìm ảnh thật sẵn có trong dự án trước, bạn cũng có thể tự chuẩn bị ảnh tham chiếu và dùng kế hoạch gắn ảnh `PLAN-...` để viết tiếp prompt bình thường. Chỉ khi xác định rõ không dùng ảnh tham chiếu mới chạy text-to-video; nếu còn thiếu ảnh tham chiếu then chốt sẽ liệt kê danh sách thiếu để bạn chốt.

## Câu hỏi thường gặp

**Prompt Seedance viết bao nhiêu chữ là hợp lý?**

Không có số chữ cố định phù hợp cho mọi cảnh. Bộ công cụ coi mức khoảng hai trăm chữ cho một cảnh đơn ngắn là kinh nghiệm tham khảo để bớt viết rườm rà, chứ không phải giới hạn trên của mô hình hay ngưỡng chất lượng; các cảnh tạo gộp nhiều cảnh, text-to-video và cảnh thoại dài tự nhiên sẽ viết dài hơn. Hãy xóa các câu sáo rỗng lặp đi lặp lại về máy quay và tính từ chung chung, viết chắc tay đặc điểm nhân vật, hành động liên tục, lời thoại từng chữ, hiệu ứng âm thanh và khung hình kết thúc; đừng vì cố ép ngắn chữ mà xóa mất động tác cốt truyện quan trọng.

**Seedance 2.0 có dùng được timestamp không?**

Hướng dẫn chính thức của bản 2.0 nêu rõ việc hỗ trợ mã thời gian chính xác chưa ổn định — không phải hoàn toàn không nhận timestamp, mà là điểm cắt dễ bị trôi. Vì vậy cấu hình 2.0 của Drama Skills đổi sang dùng "Thứ tự hành động trước sau + Số thứ tự cảnh quay", số giây chỉ giữ lại để ước lượng thời lượng nội bộ; điểm cắt chuẩn xác dựa vào khâu dựng phim sau khi tạo để cắt gọt.

**Khung hình đầu-cuối của Seedance 2.5 dùng thế nào?**

Gắn mỗi slot đầu, cuối một tấm ảnh; khi yêu cầu chặt chẽ về trạng thái kết thúc, làm thêm một ảnh khung hình cuối theo đúng điểm cuối của storyboard. Hai ảnh khung hình này cũng chiếm số thứ tự ảnh, `@图片N` trong nội dung chính đếm nối tiếp theo đúng thứ tự gắn ảnh thực tế. Còn việc khung hình đầu-cuối có thể gắn kèm thêm ảnh tham chiếu nhân vật hoặc bối cảnh khác cùng lúc hay không thì cần xem tài liệu hiện hành của API đang dùng và chạy thử xác nhận, động tác chuyển tiếp ở giữa vẫn phải xem thành phẩm để nghiệm thu.

## Liên quan

- Bài viết gốc trên website (kèm thêm ví dụ và hướng dẫn liên quan): <https://zenstory.ai/zh/drama-skills/seedance-prompts>
- [Điểm đầu, hành động liên tục, khung tham chiếu và âm thanh](../skills/short-drama-video-prompts/references/video-prompt-guide.md)
- [Cách viết prompt Seedance 2.5](../skills/short-drama-video-prompts/references/seedance-2.5.md)
- [Cách viết prompt Seedance 2.0](../skills/short-drama-video-prompts/references/seedance-2.0.md)
- [Hướng dẫn kỹ năng prompt video](../skills/short-drama-video-prompts/SKILL.md)
- Địa chỉ repo: <https://github.com/zenstory-ai/drama-skills>
