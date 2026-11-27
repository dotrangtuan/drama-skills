# Xem thử đầu ra: Trích đoạn thành phẩm thực tế

[English](real-outputs_EN.md)

Các đoạn trích dưới đây lấy từ ví dụ trong repo và các lần chạy thử thực tế ở các phiên bản được ghi chú, mỗi mục đều ghi rõ nguồn. Lược bỏ trong câu được ký hiệu bằng `……`, lược bỏ cả đoạn xuống dòng riêng; các trường không bàn tới sẽ không liệt kê.

## Một cảnh đi xuyên bốn tài liệu: storyboard truy ngược về kịch bản, tạo hình khóa chắc không lệch

Nguồn: [Ví dụ công khai `examples/creator-first/EP001`](../examples/creator-first/EP001/), được sắp xếp theo quy ước định dạng tài liệu hiện hành và đã vượt qua kiểm tra `creator_markdown_check.py`. Cùng một cảnh `SHOT-EP001-002` sẽ phụ trách một tầng riêng trên bốn tài liệu. Kịch bản chỉ viết chuyện gì đã xảy ra:

```markdown
[OS] Người của quân đoàn khác: Quân đoàn Tên Lửa á? Bốn tài khoản, cộng lại chắc được bốn người theo dõi nhỉ.

Trong loa laptop vang lên một tràng cười nhạo. Sau bàn làm việc, Chu Bạc Sâm ngồi thẳng lưng nhìn chằm chằm vào màn hình, mặt căng cứng. Trước bàn, Giang Thần chống hai tay lên mép bàn, bỗng sực tỉnh.
```

`视觉设定.md` (Thiết lập hình ảnh) viết các chi tiết ngoại hình bắt buộc phải giữ nhất quán xuyên cảnh thành từng mục, đồng thời gắn "khóa liên cảnh" cho trang phục cố định — trong đó "từ khóa cố định" là một cụm từ có thể dán nguyên văn vào prompt:

```markdown
## 人物 · 江晨 (Nhân vật · Giang Thần)
- 外观特征 (Đặc điểm ngoại hình)：Mặt dài, xương mày cao, hốc mắt sâu, tóc húi cua ngắn, vai lưng thẳng cứng. Đừng sửa thành tóc mái idol hay đồ streetwear rộng thùng thình.
- 提示词名称 (Tên trong prompt)：Jiangchen
- 连戏锁 (Khóa liên cảnh)：LOCK-JIANGCHEN-DRESS《江晨松枝绿常服》（镜头：SHOT-EP001-002、SHOT-EP001-003、SHOT-EP001-007、……；
  图片提示词项：IMG-JIANGCHEN-SHEET）· 锁定词 (Từ khóa cố định)：pine-green lapel service jacket
```

`分镜.md` (Storyboard) ghi rõ điểm đầu, hành động, điểm cuối cùng lý do chuyển máy của cảnh này; "Prompt khung hình đầu" chỉ vẽ khoảnh khắc mở đầu, viết xong thì đối chiếu khung hình để kiểm đếm các nhân vật, bối cảnh và đạo cụ cần nhận diện ngoại hình, tạo hình hay bài trí không gian rồi bổ sung đủ "Thiết lập xuất hiện" — từ khóa cố định xuất hiện nguyên văn trong nội dung prompt khung hình đầu:

```markdown
## SHOT-EP001-002 · 四个号，四个粉 (Bốn tài khoản, bốn người theo dõi)
- 来源 (Nguồn)：EP001-SC001
- 时长 (Thời lượng)：4s
- 运镜 (Chuyển máy)：Đẩy máy chậm, bắt đầu lúc tiếng cười nhạo lớn nhất, lướt qua mặt sau laptop đẩy về phía sau bàn, dừng ở khuôn mặt căng cứng của Chu Bạc Sâm; tràng cười này nhắm thẳng vào anh ta.
- 起点 (Điểm đầu)：Chu Bạc Sâm ngồi thẳng lưng đối diện laptop, tay phải đặt cạnh cốc trà; Giang Thần úp hai lòng bàn tay chống lên mép bàn kính, ánh mắt lơ đãng.
- 动作 (Hành động)：Tiếng cười nhạo dội tới, hàm Chu Bạc Sâm siết chặt, lưng càng thẳng thêm một phần; Giang Thần chớp mắt một cái, ánh mắt bỗng tập trung lại.
- 终点 (Điểm cuối)：Khung hình dừng ở gương mặt căng cứng của Chu Bạc Sâm và ánh sáng lạnh từ màn hình; Giang Thần vẫn chống tay lên mép bàn, giữ ở rìa phải khung hình.
- 输入参考图 (Ảnh tham chiếu đầu vào)：无（文生视频）(Không - Text-to-video).
- 出场设定 (Thiết lập xuất hiện)：《视觉设定.md》·人物「江晨」（控制：外貌、体态、本集造型）；人物「周薄森」（控制：外貌、体态、本集造型）；
  地点「副团长办公室」（控制：清玻璃桌面、杯垫、文件夹书柜、卷帘窗光）；道具「笔记本电脑」（控制：银色轻薄机身、盖角红贴签）；
  道具「玻璃泡茶杯」（控制：双层玻璃杯身、沉底茶叶）。

### 首帧提示词 (Prompt khung hình đầu)
> 9:16 vertical two-person medium shot in a present-day army arts-troupe office, framed at chest height: Jiangchen, a lean
> young man in a pine-green lapel service jacket, stands mid-ground on frame right …… with both palms flat on the glass and a
> dazed, unfocused look; Zhoubosen, a broad square-faced middle-aged officer, sits bolt upright behind the desk …… facing a
> thin silver laptop whose lid faces the camera, …… his right hand beside a double-walled glass tea tumbler on a dark round
> coaster; …… no text, no logo.
```

`视频提示词.md` (Prompt video) mở đầu bằng một câu "Khung hình mở đầu" (开场画面) để chốt nhân vật và môi trường (từ khóa cố định nằm nguyên văn bên trong), sau đó dùng "Quá trình hành động" (动作过程) và phần nội dung sao chép để viết rõ biến đổi hành động mà mô hình diễn được, chuyển máy theo đúng storyboard và trạng thái kết thúc rõ ràng:

```markdown
## MOTION-EP001-002 · 四个号，四个粉
- 分镜：SHOT-EP001-002
- 时长：4s
- 生成方式：文生视频 (Text-to-video)
- 输入参考图：无（文生视频）。
- 开场画面：In a present-day army arts-troupe office with a bookcase of blue document binders ……, a lean young East Asian
  man in a pine-green lapel service jacket stands mid-ground on frame right with both palms flat on the front edge of a
  light-oak desk with a clear glass top and a dazed look, ……
- 起始帧 (Khung hình đầu)：Chu Bạc Sâm ngồi thẳng lưng đối diện laptop, Giang Thần chống tay lên mép bàn ngơ ngác.
- 动作过程 (Quá trình hành động)：Tiếng cười dội tới → Hàm Chu Bạc Sâm siết chặt, lưng thẳng thêm, Giang Thần chớp mắt tỉnh táo lại → Máy đẩy tới gương mặt căng cứng của Chu Bạc Sâm
- 终点 (Điểm cuối)：Khung hình dừng ở gương mặt căng cứng của Chu Bạc Sâm và ánh sáng lạnh từ màn hình, Giang Thần giữ ở rìa phải khung hình.

### 可复制提示词 (Prompt có thể sao chép)
> …… Laughter keeps pouring out of the laptop's small speaker. The seated officer's jaw tightens and his back straightens a
> little more. The young man blinks once and his eyes snap into focus. At the loudest point of the laughter, the camera moves
> steadily forward past the back of the laptop and stops when the seated officer's tight face fills the middle of the frame,
> the young man remaining at the right edge. ……
```

Bốn bản gốc: [`剧本.md`](../examples/creator-first/EP001/剧本.md) ·
[`视觉设定.md`](../examples/creator-first/EP001/视觉设定.md) ·
[`分镜.md`](../examples/creator-first/EP001/分镜.md) ·
[`视频提示词.md`](../examples/creator-first/EP001/视频提示词.md). Xem giải thích về 3 lớp chống lỗi raccord tại
[Làm thế nào để giữ nhất quán xuyên cảnh](character-consistency-across-shots.md).

## Trình kiểm tra bắt được gì: cố tình sửa sai hai chỗ trong file mẫu

Nguồn: cùng ví dụ công khai ở mục trên. `creator_markdown_check.py` tuân theo **nguyên tắc cổng mềm (soft-gate)** — chỉ đặt mức chặn cứng `ERROR` cho các kiểm tra máy móc và an toàn chắc chắn 100% xuyên tài liệu; các nhắc nhở mang tính gợi ý/heuristic khác chỉ xuất `WARNING` để rà soát lại, còn kiểm tra ngữ nghĩa và độ trung thực liên cảnh giao cho `short-drama-review` xử lý. Chạy nguyên bản mẫu thì qua ngay; nhưng nếu cố tình viết sai "周薄森" trong thiết lập xuất hiện của `SHOT-EP001-002` thành "周博森", rồi đổi thời lượng của `MOTION-EP001-003` từ `2s` thành `3s`, nó sẽ báo thẳng nguyên nhân cụ thể chứ không chỉ nói chung chung "kiểm tra thất bại":

```text
$ python3 skills/short-drama/scripts/creator_markdown_check.py examples/creator-first/EP001 --project-root examples/creator-first
OK: examples/creator-first/EP001

$ python3 skills/short-drama/scripts/creator_markdown_check.py <bản sao bị sửa sai>/EP001 --project-root <bản sao bị sửa sai>
ERROR: SHOT-EP001-002: 出场设定指向不存在的《视觉设定.md》条目: 人物「周博森」
ERROR: SHOT-EP001-003: 分镜时长 2 秒与视频提示词 3 秒不一致；视频提示词时长必须与分镜一致
```

Nó còn kiểm tra xác định: `来源` của mỗi cảnh phải bắt đầu bằng mã phân cảnh có thật trong `《剧本.md》`; mỗi cảnh trong kịch bản đều có cảnh quay tương ứng hoặc được ghi vào "Phân cảnh chưa quay" (未拍场次) kèm lý do; mọi mục `SHOT-...`/`IMG-...` mà "Thiết lập xuất hiện", "Mục prompt ảnh" và khóa liên cảnh trỏ tới đều có thật; `MOTION-...` trỏ tới `SHOT-...` tồn tại và thời lượng bằng khít nhau; các thành viên của `GROUP-...` cùng phân cảnh và nằm sát nhau, tổng thời lượng bằng tổng các thành viên và phủ trọn không trùng lặp không bỏ sót; file ảnh hoặc audio mà `REF-*` / `REF-VOICE-*` trỏ tới thực sự tồn tại trong thư mục dự án, đồng thời công dụng, thứ tự và ranh giới kiểm soát đúng cú pháp slot. Các vấn đề không chắc chắn 100% như thiếu tên trong prompt đa ngôn ngữ chỉ xuất `WARNING` mềm nhắc kiểm tra lại, còn việc giữ nguyên từ khóa khóa liên cảnh trong nội dung, khớp khẩu hình và truy nguyên lời thoại sẽ do `short-drama-review` kiểm duyệt theo ngữ cảnh.

## Ước lượng thời lượng thoại trước khi chốt độ dài cảnh, dựng phim cắt theo số đo thực tế

Nguồn: một lần chạy thực tế ở phiên bản v0.6.6 (khối code bên dưới giữ nguyên tên trường lịch sử của phiên bản đó); video mẫu trong README đến từ lần dựng này. Ở giai đoạn storyboard, thời lượng đọc thực tế của từng câu thoại được ước lượng sẵn vào độ dài cảnh, căn cứ ước lượng ghi trong mục "Âm thanh" (声音); tạo 7 giây là để chừa dư địa cho phần dừng cuối hình, còn thời lượng mục tiêu thành phẩm ghi riêng một dòng:

```markdown
## SHOT-EP001-017 · 诸君，且听龙吟 (Chư quân, hãy nghe tiếng rồng ngâm)
- 来源：EP001-SC003「江晨（对着空剪辑室）：诸君，且听龙吟。」
- 时长：7s
- 成片目标时长 (Thời lượng mục tiêu thành phẩm)：6.5s。……Giây 6.5–7 là khoảng dư giữ nhịp dừng khung hình; ở khâu dựng phim cắt bỏ 0.5 giây cuối này.
- 声音 (Âm thanh)：Giang Thần 1 câu, 6 chữ phát âm, theo tốc độ 4.1 chữ/giây khoảng 1.5 giây (ước lượng văn bản: bình thường anh ta nói nhanh, ngắt câu gọn, câu này nén chậm lại nửa nhịp, chừa khoảng cách giữa các chữ).
  Phân bổ cho 7 giây tạo video: đọc xong kết quả trên màn hình 1.4 giây + thở ra chậm và thả lỏng vai 1.5 giây + ngước mắt 0.7 giây + nói xong 1.5 giây
  + kéo lùi về khung dừng và ngưng một nhịp 1.4 giây (mục tiêu thành phẩm 6.5 giây cắt ở đây) + giữ khung dừng 0.5 giây, 0.5 giây cuối này cắt bỏ khi dựng.……
- 输入参考图：PLAN-SHOT-START（顺序：1）· SHOT-EP001-017《本镜冻结关键帧》（用途：起始帧；控制：本镜起始构图……）；
  PLAN-JC-LOOK-C（顺序：2）· IMG-JIANGCHEN-LOOK-C《江晨干泥凌晨作训服状态板》（用途：造型状态；……）；……
```

Cảnh này được viết thành prompt image-to-video theo MiniMax H3. Cụm từ khóa cố định của bộ quân phục dã chiến của Giang Thần trong `《视觉设定.md》` là `olive drab field fatigue uniform with blank collar tabs` xuất hiện nguyên văn trong `subject_definitions`, lời thoại chỉ ghi từng chữ bên trong thẻ `<d>`:

```markdown
## MOTION-EP001-017 · 诸君，且听龙吟
- 生成方式：图生视频 (Image-to-video)

### 可复制提示词
> subject_definitions: <Subject 1> is Jiang Chen, the young man in <Picture 2>: …… he wears a full olive drab field fatigue
> uniform with blank collar tabs with two buttons undone and the collar turned out …… <Picture 1> is the opening composition of this shot.
> ……
> detailed_description: [Shot 1] …… From about 3.6 seconds he speaks, half a step slower than his usual pace with a small gap
> between characters, the line addressed to a room with nobody in it: <Subject 1> (S2) <d>[Chinese] 诸君，且听龙吟。</d> ……
> ……
> non_diegetic_music: N/A
```

Sau khi tạo xong tư liệu, từng nhát cắt trong `剪辑单.md` đều ghi rõ chuyện gì diễn ra trên hình, phụ đề lấy từng chữ từ kịch bản, các mốc thời gian lấy từ kết quả đo thực tế trên tư liệu nguồn:

```markdown
# EP001 剪辑单 (Danh sách dựng EP001)
- 成片目标时长：25.00 秒
- 画幅与帧率：9:16 · 768×1344 · 24fps
- 交付响度：-16 LUFS
- 未采用镜头：MOTION-EP001-001 至 MOTION-EP001-009（理由：文件缺失——本次只生产 SC003 一场）；……

## CUT-EP001-003 · 全押抖手
- 来源：MOTION-EP001-012 · 制作成果/video/MOTION-EP001-012.mp4
- 入点 (Điểm vào)：1.20
- 出点 (Điểm ra)：4.20
- 时长 (Thời lượng)：3.00
- 取舍 (Lý do chọn cắt)：Điểm vào = lùi trước 0.84 giây so với khoảng phát âm đo thực tế (2.04–3.20 giây trong file gốc), tay đã đặt trên chuột; Điểm ra = giữ thêm 1.00 giây sau khi dứt câu, nút Gửi đã sáng lên
- 字幕 (Phụ đề)：全押抖手

## CUT-EP001-008 · 诸君，且听龙吟
- 来源：MOTION-EP001-017 · 制作成果/video/MOTION-EP001-017.mp4
- 入点：2.00
- 出点：7.00
- 时长：5.00
- 取舍：Điểm vào = 1.5 giây đầu nhìn chằm chằm bị lặp nhịp lấy đà trước khi đăng của đoạn trước, cắt bỏ cả đoạn, vào từ lúc người nghiêng về trước; Điểm ra = phát âm kết câu đo thực tế ở giây 6.82 trong file gốc,
  để điểm ra tới 7.00 giây, động tác ngả người ra sau đã hoàn tất (tổng độ dài tư liệu 7.29 giây, phần dư dùng được chỉ còn 0.29 giây)
- 字幕：诸君，且听龙吟
```

`edit_tool.py check` kiểm tra điểm vào/ra và thời lượng có khớp không, phụ đề có tìm thấy từng chữ trong kịch bản không, và đưa ra nhắc nhở không chặn render nếu tư liệu được cập nhật muộn hơn danh sách dựng; `verify` chỉ xuất số liệu thực đo. Trong `RUN-LOG` của lượt chạy này có ghi lại rằng chính người viết ra hai bước kiểm tra này là người đầu tiên bị chúng chặn lại: tác giả ước lượng cửa sổ thời gian phụ đề theo bản gỡ băng giọng nói bị vượt quá khoảng đoạn cắt nên bị `check` chặn; khung hình ghi `1080×1920` trong khi tư liệu thực tế là `768×1344` nên bị `verify` chặn. Cùng bản ghi đó còn lưu lại hai kết luận thực đo: chạy `loudnorm` một lượt rơi vào `-12.33 LUFS` (lệch mục tiêu `3.7 dB`), chạy hai lượt mới ép chuẩn về `-15.79`; nhận diện giọng nói nghe nhầm "诸君，且听龙吟" thành "朱军且听龙银", nên bản gỡ băng chỉ dùng để định vị mốc bắt đầu/kết thúc phát âm, còn phụ đề luôn lấy từ nguyên văn kịch bản.

Bản gốc của lần chạy thực tế này — [Danh sách dựng](https://github.com/zenstory-ai/drama-skills/blob/004d945d452f4eb607c5820f437218217af60f6e/evaluations/%E8%AE%A9%E4%BD%A0%E7%AE%A1%E8%B4%A6%E5%8F%B7/reference-run-0.6.6/%E5%89%A7%E9%9B%86/EP001/%E5%89%AA%E8%BE%91%E5%8D%95.md),
[Storyboard 21 cảnh](https://github.com/zenstory-ai/drama-skills/blob/004d945d452f4eb607c5820f437218217af60f6e/evaluations/%E8%AE%A9%E4%BD%A0%E7%AE%A1%E8%B4%A6%E5%8F%B7/reference-run-0.6.6/%E5%89%A7%E9%9B%86/EP001/%E5%88%86%E9%95%9C.md)
và [RUN-LOG](https://github.com/zenstory-ai/drama-skills/blob/004d945d452f4eb607c5820f437218217af60f6e/evaluations/%E8%AE%A9%E4%BD%A1%E7%AE%A1%E8%B4%A6%E5%8F%B7/reference-run-0.6.6/RUN-LOG.md) — cùng 8 đoạn tư liệu và thành phẩm đều nằm ở commit `004d945`, theo quy tắc repo không giữ lại trong thư mục code hiện hành. Chúng được viết theo quy tắc cũ của v0.6.6; khi chạy lại bằng trình kiểm tra hiện nay ngoài việc đổi tên trường và kiểm tra phân giải tham chiếu chéo, 13 mã cảnh chưa dùng trong danh sách dựng cũng phải liệt kê từng mã (không còn hỗ trợ viết tắt theo dải), cách sửa khi nâng cấp dự án cũ xem mục Câu hỏi thường gặp [「Cần làm gì sau khi nâng cấp lên phiên bản mới」](../README.md#cần-làm-gì-sau-khi-nâng-cấp-lên-phiên-bản-mới).

## Đánh giá nhanh nguyên tác được đối chiếu lại bằng kết quả tách toàn bộ

Nguồn: `evaluations/让你管账号/reference-run` (chạy thực tế bản v0.4.2). `short-drama-novel-analyze` lấy mẫu cách đều 12 chương để đánh giá nhanh trước, rồi tách toàn bộ 20 chương; sau khi tách xong toàn bộ thì quay lại đối chiếu từng nhận định đánh giá nhanh xem nhận định nào bị bác bỏ (bảng gốc 7 dòng, trích 4 dòng):

| Nhận định khi đánh giá nhanh mẫu | Kết quả tách toàn bộ | Kết luận |
|---|---|---|
| Khung truyện là thăng cấp lưu + tuyến trả thù nhẹ | Đúng. Hai lần khép kín nhiệm vụ, tuyến đối thủ ở chương 13–17 không đẩy tuyến chính | **Không bị bác bỏ** |
| Quay trực tiếp được (`screen_ready`) khoảng 67% | Trong tổng số 24 tập đề xuất có 19 tập quay trực tiếp được `screen_ready` (79%), 5 tập cần bổ sung thể hiện hình ảnh `needs_carrier`, tự sự thuần chữ `prose_only` là 0 tập | **Bị bác bỏ (hơi bảo thủ)**. Lý do bên dưới |
| Chương 13 là tự sự thuần chữ (`prose_only`) | Nhìn toàn bộ thì không đúng. Vai trò cốt truyện của chương 13 (đối thủ xuất hiện và dựng cáo buộc) hoàn toàn có thể diễn bằng một người trước bàn dựng phim; lúc lấy mẫu đã nhầm "đoạn bình luận cư dân mạng dài" thành bản thân vai trò cốt truyện, thực ra đó chỉ là cách viết văn của nguyên tác | **Bị bác bỏ** |
| Quy mô phân tập 22–26 tập | Thực tế cắt ra 24 tập | **Không bị bác bỏ** |

> **Hai nhận định bị bác bỏ có cùng một nguyên nhân**: Ở giai đoạn lấy mẫu rất dễ nhầm "nguyên tác viết bằng hình thức gì" thành "đoạn kịch này có quay được không".
> Chương 13 đầy màn hình là bình luận của cư dân mạng, thoạt nhìn tưởng không quay thành hình được, nhưng vai trò của nó trong truyện là để đối thủ xuất hiện gây khó dễ — điều này hoàn toàn quay thành hành động cụ thể được.
> Khi đánh giá nhanh cuốn sách tiếp theo, nên xem chương này đóng vai trò kịch tính gì trước, rồi mới xem nguyên tác dùng hình thức thể hiện nào.

(Người thực hiện lần này đã đọc lướt toàn bộ cuốn sách từ trước, "Tuyên bố của người thực hiện" ở đầu `triage.md` ghi rõ kết quả đối chiếu vì vậy mang tính lạc quan hơn: nó minh họa cách quay lại kiểm tra đối chiếu, không đo được độ chính xác của việc lấy mẫu mù.)
Trong bản ghi chạy thực tế v0.4.2 này, mỗi tập đề xuất đều mang `source_ref` / `chapter_range` trỏ về chỉ mục chương, `creator_acceptance` đồng loạt điền `pending`; quy trình hiện hành đổi sang ghi bản ghi nhẹ chứa các trường cốt lõi như `chapter_range`, `payoffs` để chuyển sang giai đoạn phát triển câu chuyện (`short-drama-develop`) cho người sáng tác chốt.
Bản gốc: [`triage.md`](../evaluations/让你管账号/reference-run/项目开发/source-analysis/triage.md) ·
[`adaptation-value.md`](../evaluations/让你管账号/reference-run/项目开发/source-analysis/adaptation-value.md) ·
[`episode-candidates.jsonl`](../evaluations/让你管账号/reference-run/项目开发/source-analysis/episode-candidates.jsonl)

## Bảng hiện thực hóa thiết lập nguyên tác: mỗi thiết lập then chốt ghi rõ quay ở tập nào, khung hình nào

Nguồn như trên. `short-drama-develop` lập bảng các thiết lập then chốt không thể sửa của nguyên tác, mỗi dòng đều phải trả lời được "khán giả nhìn vào khung hình nào để hiểu được nó"; phần nào tạm thời chưa giải thích ở tập đầu thì ghi rõ để dành đến tập thứ mấy (bảng gốc 9 dòng, trích 3 dòng):

| ID | Thiết lập then chốt của nguyên tác | Cách hiện thực hóa trong lượt này |
|---|---|---|
| F-W2 | **Truyền thông mới của thế giới này nhìn chung lạc hậu**: không chỉ quân đội, cả ngành cũng đếm trên đầu ngón tay số blogger trên vạn follow | **Hiện thực hóa ở EP001**. Thể hiện hình ảnh: nhân vật chính lướt tới trang bảng xếp hạng ngành của nền tảng, số người theo dõi của blogger đứng đầu chỉ có 4 chữ số. Con số này tạo độ tương phản với quy mô kiếp trước của anh ta, khán giả tự nhìn là rút ra kết luận |
| F-C5 | Nhân vật chính không biết âm nhạc, kiếp trước toàn thuê cố vấn âm nhạc, ngay cả bản nhạc nổi tiếng cũng không chép ra nổi | **Hiện thực hóa ở EP001**. Thể hiện hình ảnh: anh ta viết hai chữ "Nhạc nền" rồi ngòi bút khựng lại, quăng bút đi |
| F-SYS-COST | Thiết bị có cái giá phải trả | **Ghi rõ để dành đến tập 7 (EP007) mới giải thích** (cái giá lần đầu lộ diện trên hình). EP001 chỉ gieo phục bút quy tắc, tạm chưa tiết lộ |

Lượt này trước khi bắt tay viết EP001 đã làm rõ bảng quy tắc nền của "bàn tay vàng" (phạm vi áp dụng, điều kiện mất tác dụng và cái giá sử dụng) để người sáng tác xác nhận, rồi trong phim mới lật mở dần theo từng tập; đây là cách làm thủ công phổ biến ở giai đoạn phát triển câu chuyện, tránh viết đến ngõ cụt rồi mới vá quy tắc đột ngột không có lót đường để cứu vãn:

> DEV-04 · Cái giá sử dụng: Mọi thứ thiết bị đưa cho đều bị thế giới này coi là tài năng của chính anh ta. Sự hiểu nhầm này không thể thanh minh — hễ anh ta phủ nhận,
> năng lực do thiết bị ban cho sẽ mất hiệu lực trong lần biểu diễn đó. Lần đầu có hiệu lực: EP001 (cái giá lần đầu nhìn thấy ở EP007).

Bản gốc: [`creative-brief.md`](../evaluations/让你管账号/reference-run/项目开发/creative-brief.md) ·
[`story-engine.md`](../evaluations/让你管账号/reference-run/项目开发/story-engine.md) ·
[`episode-map.jsonl`](../evaluations/让你管账号/reference-run/项目开发/episode-map.jsonl)

## Những nhận định về mô hình trong skill đều đã được đối chiếu bằng kết quả tạo thực tế trước

Nguồn: `evaluations/model-behavior-probes.md`. Dưới đây trích 4 đợt kiểm tra thực tế tháng 9/2026 (MiniMax H3, Seedance 2.0/2.5, gpt-image-2). Bản tóm tắt ghi lại cỡ mẫu, cách thử nghiệm và phạm vi áp dụng, âm thanh và video gốc được lưu ngoài repo; các kết quả này chỉ đại diện cho biểu hiện tại thời điểm thử nghiệm, không bao phủ toàn bộ năng lực hoặc mọi cách gọi của mô hình.

| Hạng mục thử nghiệm | Mẫu và kết quả | Dùng cho phán đoán nào |
|---|---|---|
| Thoại tiếng Trung H3 | Cùng một cảnh chạy 20 lần, 7–108 chữ, 5–13 giây; tốc độ nói tự nhiên khoảng 4.1 chữ/giây, khi mật độ chữ dày sẽ nói gấp hoặc bị cắt cụt | Dùng làm tham khảo ước lượng thời gian để người sáng tác chỉnh tay bất cứ lúc nào; 50 chữ / 5 giây vẫn đọc hết, không thể kẻ vạch cứng "quá 9 chữ/giây chắc chắn bị cắt" |
| Điểm cắt nhiều cảnh | Yêu cầu cắt ở giây thứ 4: H3 đạt 3.96/4.04/4.12 giây, 2.5 đạt 3.71/4.29/4.46 giây; 2.0 không chỉ định số giây rơi vào 5.21–5.54 giây | Vị trí điểm cắt đo thực tế; không phải cam kết độ chính xác, cũng không phải đối chiếu chặt chẽ trên cùng một bộ cú pháp |
| Khẩu hình người nói H3 | Cùng một cảnh (đứa trẻ ở xa hét một câu, shipper ở gần không nói), 3 nhóm mỗi nhóm 6 lần, 6 giây. Nhóm mà shipper vẫn nhìn thẳng vào ống kính suốt lúc thoại: cách viết cũ 2/3 lần bị nhảy khẩu hình sang shipper, đứa trẻ ngậm miệng; khi thêm mô tả chất giọng và ghi chú đang trong khung hình cho người nói, đặt thoại ngay sau câu hành động, và ghi rõ shipper ngậm miệng không nói thì cả 3 lần khẩu hình đều rơi đúng vào đứa trẻ…… | Bản thân âm thanh không ghép nhầm, cái sai là khẩu hình dễ bị hút vào gương mặt chính diện nổi bật nhất trong khung hình…… Cỡ mẫu nhỏ, sau khi tạo vẫn cần kiểm tra thủ công xem khẩu hình rơi vào mặt ai |
| Nối tiếp bằng khung hình cuối thực tế | 2 lần gắn khung hình cuối thực tế của đoạn trước đều giữ được sự liền mạch đầu cảnh, 2 lần chỉ dựa vào mô tả chữ đều không giữ được | Khi cần động tác liên tục xuyên cảnh, ưu tiên gắn khung hình cuối được tạo thực tế làm tham chiếu |

Bảng đầy đủ và giải thích điều kiện thực đo: [Tóm tắt quan sát hành vi mô hình](../evaluations/model-behavior-probes.md).
