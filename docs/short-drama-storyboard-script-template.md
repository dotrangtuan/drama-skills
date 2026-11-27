# Cách viết kịch bản storyboard: Mẫu bảng phân cảnh phim ngắn, tách kịch bản thành từng cảnh quay

Storyboard đưa trước các hành động, đối thoại, hiệu ứng âm thanh và chữ trên màn hình bắt buộc phải đọc trong bản kịch bản đã chốt xuống từng cảnh quay (shot) cụ thể, rồi chốt xem mỗi cảnh muốn cho khán giả hiểu điều gì, nhìn từ góc độ của ai, khung hình mở đầu và kết thúc ra sao, dùng cỡ cảnh và góc máy nào, cũng như âm thanh xếp đặt thế nào. Sau khi chuyển cảnh, nhân vật là ai, ai biết thông tin gì, tay đang cầm gì, đứng ở bên nào đều phải nhất quán trước sau, nhưng không yêu cầu hai cảnh phải vẽ thành cùng một bố cục. Cảnh có đối thoại phải xếp đủ thời lượng cho cả câu thoại và hành động cần thiết trước, rồi mới chốt độ dài cảnh chứa vừa nó; bảng rút gọn hai cột tiện cho việc thông suốt ý tưởng ban đầu, còn skill thực tế của bộ công cụ này xuất định dạng Markdown mỗi cảnh một mục nhỏ.

## Mẫu kịch bản storyboard: ghi sự thật và vai trò cảnh quay trước

Dưới đây là bảng rút gọn hai cột dễ dùng khi lập kế hoạch nháp, chỉ cần thay phần trong dấu ngoặc nhọn bằng nội dung cụ thể của cảnh đó. Skill storyboard chính thức của bộ công cụ này dùng định dạng Markdown mỗi cảnh một mục nhỏ, không lấy bảng rút gọn này làm định dạng tài liệu chính thức.

| Cảnh quay | Ghi chép một cảnh |
|---|---|
| SHOT-001 | **Nguồn**: `<ID phân cảnh thật, trích dẫn ngắn cần thiết>`. **Mục đích**: `<Cảnh này giúp khán giả hiểu điều gì>`. **Hình ảnh**: `<Cỡ cảnh, góc ngang, độ cao, bên trục máy, điểm đầu/cuối chuyển máy và lý do>`. **Điểm đầu**: `<Vị trí đứng, hướng quay, vật cầm và quan hệ không gian ảnh hưởng hành động>`. **Hành động & Điểm cuối**: `<Hành động liên tục đi tới khung hình kết thúc như thế nào>`. **Âm thanh**: `<Nguyên văn câu thoại, người nói, trong/ngoài khung hình/VO, thứ tự âm thanh>`. **Ước lượng thời lượng**: `<Thời lượng thu âm thực tế, hoặc ghi rõ căn cứ ước lượng văn bản & khoảng lặng phản ứng>`. |
| SHOT-002 | Viết cảnh tiếp theo theo cùng cấu trúc; nối tiếp vị trí đứng nhân vật và vị trí đạo cụ để lại từ cuối SHOT-001, nếu có nhảy thời gian, hồi tưởng hoặc cố ý phát lại cùng một động tác thì ghi rõ — khi chuyển góc máy, đừng để thứ đã buông khỏi tay ở cảnh trước tự dưng lại quay về tay nhân vật. |

Kiểm tra 5 việc: phân cảnh nguồn có khớp kịch bản không, tình tiết then chốt có bị quay sót không, mục đích của cảnh này có rõ ràng không, thứ tự hành động và vật cầm trên tay có nhất quán trước sau không, lời thoại và hiệu ứng âm thanh có xếp đủ không. "Hành động" trong một cảnh có thể là một chuỗi động tác liền mạch, không cần tách máy móc theo số lượng động từ; khi cố ý phát lại cùng một động tác ở đoạn cao trào thì phải ghi rõ phát lại cảnh nào, đừng viết thành động tác đó xảy ra hai lần.

`short-drama-storyboard` chính thức sẽ viết theo từng mục nhỏ của mỗi cảnh: mục đích, nguồn, điểm đầu, hành động, điểm cuối, âm thanh, thời lượng và "Prompt khung hình đầu" (khung hình tĩnh ngay khoảnh khắc mở đầu cảnh quay), sau đó đối chiếu khung hình để điền thêm "Thiết lập xuất hiện" và ảnh tham chiếu. Lưu ý chỉ có mục prompt không đồng nghĩa với việc ảnh đã được tạo; khi gắn ảnh thật sẵn có cũng phải xem kỹ trong ảnh vẽ gì và đối chiếu đúng công dụng.

## Mỗi cột trong bảng phân cảnh phim ngắn điền thế nào

- **Số cảnh (镜号)**: Đánh số theo thứ tự `SHOT-001`, `SHOT-002`, khi sửa bản thảo những cảnh không bị đụng tới giữ nguyên số cũ.
- **Nguồn (来源)**: Mã phân cảnh kèm một câu trích dẫn ngắn từ kịch bản. Hễ kịch bản sửa, lần theo cột này sẽ định vị được ngay các cảnh cần sửa theo.
- **Mục đích cảnh quay (镜头目的)**: Một câu viết rõ ai làm gì, tại sao phải quay cảnh này — ví dụ tung bằng chứng, đặt điểm treo hồi hộp, đảo chiều công thủ, đón phản ứng của đối phương. Nếu chỉ viết hai chữ "mở đầu", lúc sửa bản thảo sẽ hoàn toàn không nhìn ra cảnh này có tác dụng gì.
- **Cỡ cảnh · Góc máy (景别·机位)**: Cỡ cảnh nhìn vào quy mô trọng tâm mà khán giả cần thấy rõ — xem khoảng cách giằng co giữa hai người dùng trung cảnh, xem đốt ngón tay siết trắng mới cắt đại đặc tả. Góc ngang (chính diện, nghiêng chéo, nghiêng ngang, sau lưng) và độ cao máy (góc thấp hất lên, ngang tầm mắt, góc cao nhìn xuống) viết tách riêng, rồi ghi chú đặt ở bên nào của trục (bên trục máy).
- **Chuyển máy (运镜)**: Máy cố định hợp với quan sát bình tĩnh và dồn nén áp lực; đẩy vào, kéo ra dùng để đổi cảm giác áp bức hoặc giải thích hoàn cảnh; lia ngang và ngẩng/cúi dùng để dẫn ánh nhìn; quay theo (tracking) dành cho nhân vật mà bản thân việc di chuyển có kịch tính. Trong cùng một khoảng thời gian đừng vừa viết cố định vừa viết di chuyển.
- **Điểm đầu, Hành động → Điểm cuối**: Điểm đầu viết vị trí đứng, hướng quay, hai tay và đạo cụ đang ở đâu; hành động viết một quá trình cụ thể đi tới điểm cuối, đặt xuống, đưa sang, lấy lại đều phải viết rõ ai chạm vào gì và cuối cùng dừng ở đâu. Cảnh sau cứ thế nối tiếp theo các kết quả này, góc máy và phạm vi lấy khung có thể đổi; khi có lược bỏ thời gian hoặc cố ý phát lại thì ghi chú riêng.
- **Đối thoại / Âm thanh**: Lời thoại chép nguyên văn từ kịch bản, ghi rõ người nói và trong khung hình hay ngoài khung hình.
- **Ước lượng thời lượng**: Nếu đã có file thu âm lồng tiếng thì tính thẳng theo khoảng phát âm thực tế; chưa thu âm thì ước lượng số giây theo số chữ thoại, tốc độ nói của nhân vật, khoảng ngừng cảm xúc và nhịp thở, ghi chú "Ước lượng văn bản" kèm lý do ước lượng.

## Năm phán đoán từ kịch bản sang cảnh quay

1. **Nội dung kịch bản rơi xuống cảnh quay trước**: Hành động, đối thoại, hiệu ứng âm thanh then chốt và chữ trên màn hình bắt buộc phải đọc đều phải rơi vào cảnh quay cụ thể; phân cảnh xác định không quay thì ghi rõ lý do. Vài câu hành động ngắn có thể gộp thành một cảnh, một đoạn đinh cũng có thể tách thành vài cảnh, không tách máy móc một-một theo đoạn văn tự nhiên.
2. **Chốt mục đích trước, rồi mới chọn cỡ cảnh**: Nghĩ kỹ trước xem cảnh này quay hành động then chốt nào, khán giả cần hiểu gì, nhìn từ góc độ của ai, mở đầu và kết thúc bắt buộc phải thấy rõ chi tiết nào, rồi mới chọn cỡ cảnh và góc máy. Bản thân việc giới thiệu môi trường, chừa khoảng lặng chờ đợi hay dư âm cảm xúc cũng có thể là mục đích của một cảnh, không cần ép cảnh nào cũng phải nhồi thêm cú twist mới.
3. **Có thay đổi mới cắt cảnh**: Chỉ thích hợp cắt cảnh khi thông tin, tiêu điểm ánh nhìn, quan hệ nhân vật, vị trí không gian hoặc nhịp độ có sự thay đổi. Trước khi cắt gắt một nhát ở cùng cỡ cảnh cùng góc độ, hãy tự hỏi nó có tác dụng gì; cắt nhảy có chủ đích (jump cut) hoặc ngưng nhịp theo phong cách riêng làm theo ý đồ người sáng tác, đừng vì muốn đổi cho khác mà tùy tiện vượt trục (cross the axis).
4. **Cùng một biến đổi trạng thái chỉ diễn một lần**: Đặt chìa khóa, đẩy cửa hoặc đưa đồ, mỗi việc chốt sẵn xem cảnh nào quay trọn vẹn động tác đó; các cảnh đặc tả và cảnh phản ứng trước sau cứ nối tiếp theo kết quả, đừng đổi góc máy lại làm lại động tác đó một lần nữa. Ở đoạn cao trào nếu muốn phát lại cùng một khoảnh khắc từ nhiều góc độ thì ghi rõ là phát lại cảnh nào, đừng quay thành nhân vật cầm đồ tới hai lượt.
5. **Xếp đủ thời lượng âm thanh trước**: Thời lượng các câu thoại nói nối tiếp nhau phải cộng dồn; hành động có thể vừa nói vừa làm thì dùng chung thời gian; hành động bắt buộc phải đợi dứt lời mới làm được thì tính thêm thời gian riêng. Khi xếp không vừa thì kéo dài thời lượng cảnh, cắt hình sang cảnh khác nhưng giữ nguyên dòng thoại (lệch âm-hình / L-cut, J-cut), hoặc nhờ tác giả tinh chỉnh nhẹ câu chữ kịch bản, không tự ý cắt xén lời thoại.

**Độ mở/thu cỡ cảnh** có thể cắt từ cảnh giới thiệu môi trường vào khoảng cách đối thoại bình thường, rồi đẩy gần hoặc cắt đặc tả khi cần nhìn rõ chi tiết hoặc phản ứng nhân vật; không yêu cầu mỗi nhát cắt phải nhảy cố định một nấc cỡ cảnh, cũng không ép mọi phân cảnh đều phải toàn cảnh lớn trước rồi mới tới cận cảnh.

**Prompt khung hình đầu** chỉ mô tả hình ảnh nhìn thấy ngay khoảnh khắc mở đầu cảnh quay: nếu trong cảnh này có động tác đưa tay lấy chìa khóa, thì trong khung hình đầu chìa khóa bắt buộc vẫn phải nằm nguyên tại chỗ cũ. "Prompt khung hình cuối" tùy chọn dùng để khóa hình ảnh kết thúc, nhưng khóa được đầu-cuối không có nghĩa động tác ở giữa chắc chắn mượt mà. Khi trong dự án đã chốt thời lượng mô hình hỗ trợ hoặc chuẩn nhịp độ tham chiếu thì làm theo cái đã chốt; khi chưa chốt thì xếp thời lượng theo nhu cầu diễn xuất thực tế của phân cảnh này, đừng đoán mò một số giây đồng loạt của nền tảng.

## Ví dụ kịch bản storyboard: một phân cảnh phòng tập tách thành bốn cảnh

Dưới đây tách một phân cảnh ở phòng tập thành bốn cảnh quay. Số giây ước lượng theo số chữ thoại và nhịp động tác, chưa vào phòng thu âm và cũng không ràng buộc với một mức thời lượng cố định của mô hình video nào. Sau khi chốt mô hình tạo video sẽ căn lại theo thời lượng mô hình hỗ trợ; nếu thấy `SHOT-004` quá dài cần tách ra, có thể tách thành hai cảnh ngay chỗ lấy lại chìa khóa, khi động tác tạm khép lại một nhịp.

> SC01 Nội cảnh · Cửa phòng tập · Đêm
> Chiếc bàn hẹp chắn ngang ở giữa. Sầm Hạ đứng bên trái bàn, tay phải bóp một chiếc chìa khóa đồng thau buộc vòng vải xanh lá; Chu Dữ ngồi bên phải. Phía sau Sầm Hạ có một chiếc ghế trống.
> Vừa nói Sầm Hạ vừa đặt chìa khóa vào chính giữa mặt bàn, rụt tay phải về.
> Sầm Hạ: Tôi về trước đây. Chìa khóa này anh cầm lấy.
> Chu Dữ ngước mắt nhìn cô, hai tay đặt trên đầu gối không nhúc nhích.
> Chu Dữ (kiềm chế): Cửa tôi có thể khóa giúp cô, nhưng chuyện giải tán nhóm, tôi không mở miệng nói thay cô với bọn họ được.
> Sầm Hạ đưa tay ra định lấy chìa khóa, đầu ngón tay dừng ngay phía trên chìa khóa, ngước mắt nhìn Chu Dữ.
> Sầm Hạ: Được, vậy tôi đợi bọn họ tới nói thẳng mặt.
> Cô dùng tay phải lấy lại chìa khóa, tay trái kéo chiếc ghế phía sau lại gần rồi ngồi xuống.

| Cảnh quay | Ghi chép |
|---|---|
| SHOT-001 | **Nguồn**: SC01 "Chìa khóa này anh cầm lấy"; **Mục đích**: Dựng lên việc cô muốn đi, anh không đỡ lời; **Hình ảnh**: Trung cảnh hai người · Ngang tầm mắt · Cố định (máy đặt một bên bàn, Sầm Hạ bên trái khung, Chu Dữ bên phải khung); **Điểm đầu**: Chìa khóa ở tay phải Sầm Hạ, giữa mặt bàn trống, Chu Dữ đặt hai tay trên đầu gối; **Hành động & Điểm cuối**: Cô đặt chìa khóa xuống giữa bàn, buông tay rụt về → Chìa khóa nằm lại trên bàn, Chu Dữ không nhận; **Âm thanh**: Sầm Hạ (trong khung): "Tôi về trước đây. Chìa khóa này anh cầm lấy." chồng lên lúc đặt chìa khóa; **Ước lượng**: 6 giây: câu ngắn 2–3 giây, phần còn lại cho việc đặt chìa khóa và anh không nhận |
| SHOT-002 | **Nguồn**: SC01 "Cửa tôi có thể khóa giúp cô"; **Mục đích**: Anh từ chối thay cô tuyên bố giải tán; **Hình ảnh**: Trung cận cảnh Chu Dữ · Ngang tầm mắt · Cố định (cùng bên trục máy, ánh nhìn hướng sang trái khung); **Điểm đầu**: Chìa khóa nằm giữa bàn, Chu Dữ không đưa tay ra; **Hành động & Điểm cuối**: Anh nói hết cả câu, tay suốt từ đầu đến cuối không chạm vào chìa khóa → Sầm Hạ vẫn chưa đưa tay ra lại; **Âm thanh**: Chu Dữ (trong khung, kiềm chế theo ghi chú ngoặc): "Cửa tôi có thể khóa giúp cô, nhưng chuyện giải tán nhóm, tôi không mở miệng nói thay cô với bọn họ được."; **Ước lượng**: 10 giây: cả câu 6–8 giây gồm khoảng ngừng, nói xong chừa khoảng 2 giây |
| SHOT-003 | **Nguồn**: SC01 "Đầu ngón tay dừng ngay phía trên chìa khóa"; **Mục đích**: Biến việc "quay lưng bỏ đi" thành một động tác làm dở; **Hình ảnh**: Trung cận cảnh Sầm Hạ · Ngang tầm mắt · Cố định (cùng bên trục máy, ánh nhìn hướng sang phải khung, tay phải và chìa khóa ở mép dưới khung hình); **Điểm đầu**: Tay phải Sầm Hạ đã rụt về, chìa khóa ở giữa bàn; **Hành động & Điểm cuối**: Tay phải cô vươn về phía chìa khóa, dừng lại ngay trước khi chạm vào, ngước mắt nhìn Chu Dữ → Tay lơ lửng phía trên chìa khóa; **Âm thanh**: Không thoại, giữ khoảng ngừng; **Ước lượng**: 6 giây: vươn tay tới lúc khựng lại khoảng 2 giây, khựng lại nhìn nhau khoảng 4 giây |
| SHOT-004 | **Nguồn**: SC01 "Được, vậy tôi đợi bọn họ tới nói thẳng mặt" cùng động tác lấy chìa khóa, kéo ghế, ngồi xuống; **Mục đích**: Cô đổi ý ngồi xuống đợi mọi người tới nói rõ, chốt chặt cục diện ở lại; **Hình ảnh**: Trung cảnh hai người · Ngang tầm mắt · Cố định (cùng bên trục máy, chiếc ghế phía sau lọt vào khung); **Điểm đầu**: Tay phải lơ lửng phía trên chìa khóa, tay trái trống; **Hành động & Điểm cuối**: Nói xong câu ngắn trước, rồi tay phải lấy lại chìa khóa, tay trái kéo ghế ngồi xuống → Sầm Hạ ngồi bên trái bàn, chìa khóa trong tay phải cô, các thành viên khác chưa tới; **Âm thanh**: Sầm Hạ (trong khung): "Được, vậy tôi đợi bọn họ tới nói thẳng mặt."; **Ước lượng**: 10 giây: câu ngắn 2–3 giây, lấy chìa khóa và ngồi xuống 4–5 giây, ngồi yên thêm một nhịp |

- **Cỡ cảnh đi theo trọng tâm cần nhìn rõ**. SHOT-001 dùng trung cảnh hai người để giới thiệu chiếc bàn hẹp, chìa khóa và khoảng cách giữa hai người, mượn động tác đặt chìa khóa để giới thiệu luôn không gian trong phòng, tiết kiệm được một cảnh toàn cảnh trống riêng; SHOT-002 cắt gần vào Chu Dữ để thấy rõ sự từ chối của anh; SHOT-003 phản công sang Sầm Hạ, trung cận cảnh đóng khung bàn tay lơ lửng giữa không trung của cô; SHOT-004 lùi lại trung cảnh hai người, đưa chiếc ghế trống sau lưng cô vào khung hình.
- **Trục không đổi**. Máy quay cả bốn cảnh đều đặt cùng một phía của chiếc bàn; trong cảnh hai người Sầm Hạ ở bên trái khung, Chu Dữ ở bên phải khung, khi cắt đơn từng người giữ hướng nhìn lần lượt sang phải và sang trái. Khi nhân vật không ở trong khung hình thì không cần gượng ép viết cô vẫn chiếm bên trái khung.
- **Chìa khóa chỉ di chuyển hai lần**. Đặt xuống thuộc về SHOT-001, lấy lại thuộc về SHOT-004; trong SHOT-002 và SHOT-003 chìa khóa luôn nằm yên giữa bàn, không ai đụng vào.

Theo ước lượng bảng trên, ba cảnh sau diễn liền mạch không thể nhét vừa vào một cảnh đơn 8 giây; thực tế cần diễn bao lâu vẫn phải lấy bản đọc thử bằng giọng thật hoặc thu âm lồng tiếng thực đo làm chuẩn. Đừng vì cố ép số giây mà chặt câu thoại của Chu Dữ thành "Cô tự nói đi", cũng đừng để Sầm Hạ chưa đợi anh nói xong đã đưa tay ra trước. Khi thiếu thời lượng, có thể chỉnh điểm cắt cảnh, làm thành kiểu hình đã cắt sang cảnh khác nhưng thoại vẫn chạy tiếp (L-cut / J-cut), hoặc để tác giả điều chỉnh khoảng ngừng và nhịp điệu lời thoại.

## Lỗi thường gặp ở storyboard và cách sửa

| Vấn đề | Cách sửa |
|---|---|
| Bảng chỉ là chép lại kịch bản | Bổ sung khán giả nhìn từ góc nào, cảnh này bắt buộc phải hiểu điều gì; chỗ nào một cảnh giải thích rõ được thì gộp lại, nhưng cũng đừng cắt sạch phần giới thiệu bối cảnh và khoảng lặng cần thiết |
| Không nhìn ra tại sao lại cắt sang cảnh này | Xem tiêu điểm ánh nhìn, quan hệ nhân vật, vị trí không gian hoặc nhịp độ có thay đổi không trước; trừ phi có thiết kế jump-cut mang tính phong cách rõ ràng, đừng vì muốn đổi mà tùy tiện vượt trục cắt bừa |
| Cùng một động tác bị diễn lại một lần nữa | Đánh dấu rõ động tác hoàn thành ở cảnh nào, các cảnh trước sau mỗi cảnh quay phản ứng gì; khi cố ý phát lại ở đoạn cao trào thì ghi chú riêng, đừng quay thành đồ trên tay nhân vật cứ tự nhân lên |
| Sau khi cắt cảnh, đạo cụ tự dưng đổi vị trí | Đối chiếu phương vị không gian và trạng thái cầm nắm ở cuối cảnh trước; không nằm trong khung hình không có nghĩa đồ vật biến mất giữa không trung, hoặc bổ sung động tác cầm/đặt, hoặc ghi rõ nhảy thời gian |
| Thoại nói xong rồi nhưng không thấy đối phương phản ứng gì | Bổ sung phản ứng thần sắc người nghe, điều phối hình thể cùng khung hình, hiệu ứng âm thanh hoặc biến đổi đạo cụ; nếu khung hình chung đã quay rõ phản ứng rồi thì không cần cố nhét thêm cảnh phản ứng đơn |
| Tưởng viết tốt khung hình đầu là giữ được cả đoạn hành động | Prompt khung hình đầu chỉ lo khung hình mở đầu, dù có bổ sung khung hình cuối cũng không kiểm soát được chuyển động ở giữa; sau khi tạo video vẫn phải xem từng đoạn kiểm tra |
| Lấy số giây cố định ép nhét lời thoại dài | Xếp cảnh theo thời gian tiêu tốn thực tế của thoại và hành động trước, rồi mới kết hợp chuẩn nhịp độ đã chốt của dự án và mức thời lượng mô hình hỗ trợ để tách/gộp cảnh |

Bảng rút gọn hai cột chỉ dùng để thông suốt ý tưởng ban đầu; khi gọi skill chính thức hãy truyền vào kịch bản và thiết lập hình ảnh đã chốt để xuất thẳng storyboard hoàn chỉnh theo định dạng Markdown mỗi cảnh một mục nhỏ.

## Làm thế nào với Drama Skills

Sau khi cài skill của repo này (tương ứng [short-drama-storyboard](../skills/short-drama-storyboard/SKILL.md)): trong Claude Code hoặc Antigravity hãy nói: "Dùng `/short-drama-storyboard` chia cảnh cho EP001, mỗi cảnh viết prompt khung hình đầu" (trong Codex viết là `$short-drama-storyboard`). Nó sẽ đọc `剧集/EP001/剧本.md` và `视觉设定.md` hiện có, xuất ra `剧集/EP001/分镜.md`; bước này chỉ ra bản thảo chữ, sẽ không tự động tạo ảnh hay tạo video — các bước viết prompt video, gọi API xuất phim hoặc kiểm duyệt toàn tập phía sau chỉ cần gọi tên riêng theo nhu cầu.

## Câu hỏi thường gặp

**Một cảnh trong kịch bản storyboard dài bao nhiêu giây?**

Không có số giây cố định chung. Xếp đủ trọn vẹn cả câu thoại, hiệu ứng âm thanh then chốt, hành động và phản ứng cần thiết trước; nếu có file thu âm lồng tiếng thì tính theo khoảng phát âm thực đo, chưa có thì ghi chú ước lượng văn bản. Sau đó mới tách/gộp theo chuẩn nhịp độ đã chốt của dự án và các mức giây mà mô hình mục tiêu hỗ trợ; khi một cảnh đơn không chứa nổi thì có thể kéo dài thời lượng cảnh, làm lệch âm-hình (L-cut/J-cut), hoặc tinh chỉnh nhẹ câu chữ kịch bản. Chỉ có một tấm ảnh khung hình đầu không đảm bảo mọi mô hình đều giữ vững trọn vẹn 5–8 giây.

**Kịch bản storyboard và kịch bản truyện khác nhau thế nào?**

Kịch bản truyện chốt ai làm gì, nói gì, phân cảnh này làm thay đổi điều gì; kịch bản storyboard tiếp nhận cốt truyện đã chốt đó, quyết định khán giả nhìn thấy và nghe thấy ở khoảng cách bao xa, góc độ nào, vào giây thứ mấy. Nếu thực sự cần sửa lời thoại, đổi thứ tự động tác hay sửa cái kết, hãy quay lại kịch bản truyện sửa chốt trước rồi mới cập nhật storyboard. Người sáng tác bắt đầu từ tiểu thuyết dài có thể xem trước [Chuyển thể tiểu thuyết thành phim ngắn](https://zenstory.ai/zh/drama-skills/novel-to-short-drama).

**Không biết vẽ thì viết kịch bản storyboard thế nào?**

Viết thẳng storyboard bằng chữ là được. Mỗi cảnh viết rõ điểm đầu, hành động, điểm cuối và sắp xếp âm thanh, kèm thêm một đoạn "Prompt khung hình đầu" mô tả rõ khung hình mở đầu đó, rồi giao cho công cụ tạo ảnh xuất ảnh tham chiếu khung hình đầu. Bản thân skill storyboard của Drama Skills chỉ xuất storyboard chữ và prompt khung hình đầu; việc xuất ảnh và xuất video đều thực hiện ở khâu sản xuất phía sau sau khi bạn xác nhận.

## Liên quan

- Bài viết gốc trên website (kèm thêm ví dụ và hướng dẫn liên quan): <https://zenstory.ai/zh/drama-skills/script-to-storyboard>
- [Không sót nguyên văn, vai trò cảnh quay, tính liên tục và thời lượng thoại](../skills/short-drama-storyboard/references/shot-craft.md)
- [Bảng phân cảnh chính thức và prompt khung hình đầu](../skills/short-drama-storyboard/SKILL.md)
- Địa chỉ repo: <https://github.com/zenstory-ai/drama-skills>
