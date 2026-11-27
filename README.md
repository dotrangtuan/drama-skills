<p align="center">
  <img src="https://raw.githubusercontent.com/zenstory-ai/zenstory/main/apps/web/public/brand/zenstory-ai-mark.svg" alt="" width="76" height="76">
</p>

<h1 align="center">Drama Skills</h1>

<p align="center">
  <b>Quy trình sáng tác phim ngắn AI dành cho biên kịch, studio truyện tranh chuyển động (motion comic) và đạo diễn: 12 kỹ năng giúp đi từ một ý tưởng hoặc nguyên tác thành kịch bản phân tập, storyboard, prompt ảnh/video và phim thành phẩm.</b>
</p>

<p align="center">
  <a href="https://zenstory.ai/zh/drama-skills"><b>Trang chủ dự án</b></a>
  &nbsp;·&nbsp;
  <a href="#cài-đặt"><b>Cài đặt</b></a>
  &nbsp;·&nbsp;
  <a href="#xem-thử-đầu-ra"><b>Xem thử đầu ra</b></a>
  &nbsp;·&nbsp;
  <a href="README_ZH.md"><b>中文</b></a>
  &nbsp;·&nbsp;
  <a href="README_EN.md"><b>English</b></a>
</p>

<p align="center">
  <a href="https://github.com/zenstory-ai/drama-skills/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/zenstory-ai/drama-skills?style=flat-square&color=22D3EE&logo=github&logoColor=white&label=Stars"></a>
  <a href="https://github.com/zenstory-ai/drama-skills/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/zenstory-ai/drama-skills?style=flat-square&color=081431&label=Release"></a>
  <img alt="Skills 12" src="https://img.shields.io/badge/Skills-12-081431?style=flat-square">
  <a href="https://www.python.org/"><img alt="Python 3.9%2B" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white"></a>
  <a href="https://github.com/zenstory-ai/drama-skills/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/zenstory-ai/drama-skills/ci.yml?style=flat-square&label=CI"></a>
  <a href="./LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-1F6FEB?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://t.me/+CZmsmvWIhb4zZTNl"><img alt="Nhóm Telegram" src="https://img.shields.io/badge/Telegram%20Group-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
</p>

https://github.com/user-attachments/assets/640db65d-bd57-4924-83de-9c5852c1db26

Đoạn video mẫu dọc 68 giây trên là phần mở đầu tập 1 của *《让你管账号》* (Bảo Cậu Quản Lý Tài Khoản): được chuyển thể từ tiểu thuyết 20 chương, chia thành 20 cảnh (shot), tạo từng cảnh rồi dựng thành phim hoàn chỉnh; phụ đề, bảng hệ thống và hiệu ứng âm thanh được lồng ở giai đoạn dựng phim. Chi phí tạo video khoảng 40 RMB.

### Thêm video mẫu: cảnh đánh đấm, cảnh quần chúng, truyện tranh thủy mặc

https://github.com/user-attachments/assets/f67e2e04-52e7-42a9-a4a0-e2864ff0f51e

## Đây là gì

Drama Skills bao phủ toàn bộ quy trình làm phim ngắn AI và truyện tranh chuyển động từ ý tưởng hoặc nguyên tác đến thành phẩm: **Phân tích nguyên tác → Kịch bản phân tập → Thiết lập hình ảnh → Prompt ảnh & Storyboard → Prompt video → Sản xuất sau khi xác nhận → Dựng phim thành phẩm → Kiểm duyệt**. Bộ công cụ được đóng gói thành 12 kỹ năng (skills) cài vào các Coding Agent quen dùng (Claude Code, Codex, Antigravity và các môi trường hỗ trợ chuẩn Agent Skill khác), sử dụng trực tiếp mô hình của Agent hiện tại để viết.

Bộ kỹ năng này được đúc kết từ dây chuyền sản xuất hằng ngày tại studio truyện tranh chuyển động của chúng tôi: từ năm 2025 đến nay đã thực hiện hơn một nghìn dự án phim ngắn AI và motion comic. Khi công cụ đồ họa tích hợp gần 80.000 dòng code không theo kịp tốc độ cập nhật của các mô hình, chúng tôi đã chắt lọc kinh nghiệm kỹ thuật và kinh nghiệm viết prompt thành bộ kỹ năng này, chuyển sang quản lý dự án bằng Agent CLI kết hợp với các file văn bản thuần túy, còn công cụ nội bộ chỉ giữ lại phần xếp hàng tạo media.

- **Năm tài liệu Markdown lưu giữ mọi quyết định sáng tác** — Duy trì theo từng giai đoạn các file `剧本.md` (Kịch bản), `视觉设定.md` (Thiết lập hình ảnh), `分镜.md` (Storyboard), `图片提示词.md` (Prompt ảnh), `视频提示词.md` (Prompt video), và khi dựng phim sẽ thêm `剪辑单.md` (Danh sách dựng); nếu chỉ làm một số giai đoạn thì chỉ bàn giao các tài liệu tương ứng.
- **Giấy trắng mực đen chống lỗi sai raccord (liên kết cảnh)** — Trang phục và tạo hình giữ nguyên qua nhiều cảnh được viết thành cụm từ cố định có thể dán nguyên văn vào prompt (khóa liên cảnh / continuity lock và từ khóa cố định), khung hình đầu mỗi cảnh ghi rõ thiết lập nhân vật xuất hiện, và script kiểm tra sẽ tự động đối chiếu tham chiếu chéo giữa các tài liệu.
- **Xem trước rồi mới xác nhận chi tiền tạo media** — Các tác vụ tạo ảnh, video (hỗ trợ cả từng cảnh đơn lẻ và tạo gộp nhiều cảnh `GROUP-*`), lồng tiếng và nhạc nền đều hỗ trợ xem trước toàn bộ lô, liệt kê rõ số lượng, nội dung, ảnh tham chiếu và thông số trong file; chỉ sau khi xác nhận rõ ràng mới gọi hàng loạt API bên ngoài. Khóa API của nền tảng được giữ ngoài dự án, tài liệu và các kỹ năng tiền kỳ không bị ràng buộc với bất kỳ nền tảng cụ thể nào.
- **Dựng phim thành phẩm cũng nằm sẵn trong bộ công cụ** — Kỹ năng dựng phim ghi rõ lý do chọn điểm vào/điểm ra (in/out point) cho từng đoạn, phụ đề lấy từng chữ từ kịch bản, chuẩn hóa độ lớn âm thanh (loudness) rồi xuất thành phẩm; các script kiểm tra và đo lường chỉ liệt kê kết quả đối chiếu và số liệu thực đo, không tự ý quyết định thay con người về mặt sáng tạo.

> **Ranh giới giữa tầng hướng dẫn sáng tác và script tự động hóa**: Phương pháp sáng tác, quy chuẩn kịch bản/storyboard/prompt và góc nhìn kiểm duyệt trong từng kỹ năng không bị ràng buộc bởi ngôn ngữ, tỷ lệ khung hình hay cấu trúc thư mục, có thể áp dụng trực tiếp cho mọi ngôn ngữ hoặc dự án sẵn có. Các script tự động hóa cục bộ (kiểm tra chéo tài liệu, bàn làm việc sáng tác, bàn giao sản xuất và render dựng phim) hiện hướng tới cấu trúc dự án tiếng Trung tiêu chuẩn, yêu cầu sử dụng đúng tên file quy ước của 5 tài liệu tiếng Trung trên cùng `剪辑单.md` và các trường Markdown tiếng Trung.

## Cài đặt

Điều kiện tiên quyết: Đã sử dụng Claude Code, Codex, Antigravity hoặc các Coding Agent hỗ trợ chuẩn Agent Skill, và terminal có thể chạy `npx` (Node.js).

```bash
npx skills add zenstory-ai/drama-skills -y -g
```

`-g` là cài đặt toàn cục (global), bỏ cờ này sẽ chỉ cài vào thư mục hiện tại; **khi cần cập nhật chỉ cần chạy lại đúng lệnh này**. 7 kỹ năng có kèm script yêu cầu **Python 3.9 trở lên** (5 kỹ năng tài liệu kiến thức thuần túy còn lại không có phụ thuộc runtime). `short-drama-edit` (dựng phim thành phẩm) và `short-drama-breakdown` (đo lường/phân tích ngược video tham chiếu) cần cài thêm `ffmpeg` / `ffprobe`; khi bật tùy chọn bảng chữ phức tạp bằng Remotion hoặc lớp phụ đề động thì cần thêm `Node.js` / `npm` / `npx` (với cảnh thẻ chữ thông thường, có hỗ trợ `--screen-text-mode` để hạ xuống xuất trực tiếp bằng `ffmpeg` mà không cần cài Node/Remotion).

Với các nền tảng hỗ trợ import trực tiếp kho GitHub (như WorkBuddy, xem [hướng dẫn đầy đủ](https://zhuanlan.zhihu.com/p/2088046501696222384) do cộng đồng tổng hợp), bạn cũng có thể nói trực tiếp với Agent:

```
Cài đặt các kỹ năng này https://github.com/zenstory-ai/drama-skills
```

<details>
<summary>Cài đặt thủ công bằng symlink (có thể cài toàn bộ hoặc chỉ liên kết những kỹ năng cần dùng)</summary>

```bash
git clone https://github.com/zenstory-ai/drama-skills.git && cd drama-skills

# Claude Code
mkdir -p "$HOME/.claude/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "$HOME/.claude/skills/$(basename "$skill")"
done

# Codex
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "${CODEX_HOME:-$HOME/.codex}/skills/$(basename "$skill")"
done

# Antigravity (CLI / IDE / App, cài đặt toàn cục)
mkdir -p "$HOME/.gemini/config/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "$HOME/.gemini/config/skills/$(basename "$skill")"
done
```

Mỗi thư mục kỹ năng đều có thể cài đặt độc lập; nếu chỉ dùng một năng lực nào đó thì chỉ cần tạo symlink tới thư mục tương ứng. `short-drama` phụ trách khởi tạo dự án, điều phối giai đoạn và bàn làm việc cục bộ (dashboard). Nếu chỉ muốn bật trong một dự án đơn lẻ, Antigravity cũng hỗ trợ liên kết các kỹ năng cần thiết vào `.agents/skills/` ở thư mục gốc dự án (khi mở trực tiếp bản sao của repo này trong Antigravity, `.agents/skills.json` sẽ tự động nạp toàn bộ 12 kỹ năng); trong Antigravity CLI (`agy`), sau khi thêm liên kết chỉ cần chạy `/skills reload` để áp dụng.

</details>

Bạn cũng có thể tìm và cài đặt trên [ClawHub](https://clawhub.ai/) (xem danh sách tại [`.clawhub/publish.json`](.clawhub/publish.json)). Bản thân các kỹ năng dùng tên thống nhất, độc lập với nền tảng (như `short-drama`, `short-drama-write`), tiền tố gọi lệnh thay đổi tùy môi trường chạy: Claude Code và Antigravity dùng `/short-drama`, Codex dùng `$short-drama`, các môi trường hỗ trợ chuẩn Agent Skill khác dùng trực tiếp tên kỹ năng hoặc mô tả tác vụ bằng ngôn ngữ tự nhiên; các ví dụ bên dưới thống nhất dùng `$`, bạn chỉ cần thay thế hoặc bỏ tiền tố tùy theo công cụ đang dùng.

> Xem lịch sử thay đổi phiên bản tại [CHANGELOG.md](CHANGELOG.md) và [Releases](https://github.com/zenstory-ai/drama-skills/releases); xem hướng dẫn nâng cấp dự án cũ tại [「Cần làm gì sau khi nâng cấp lên phiên bản mới」](#cần-làm-gì-sau-khi-nâng-cấp-lên-phiên-bản-mới).

## Bắt đầu nhanh

Sửa lại các yêu cầu bên dưới theo dự án thực tế của bạn rồi gửi cho Agent:

```
# 0. Khi có nguyên tác (tùy chọn): đánh giá nhanh bằng cách lấy mẫu trước, rồi mới quyết định có tách cả cuốn không
Dùng $short-drama-novel-analyze đánh giá nhanh 输入/这本小说.txt, cho tôi biết trước là có đáng chuyển thể/tách không

# Khi có phim đối chiếu hoặc video tham chiếu (tùy chọn): phân tích chênh lệch nhịp độ, hoặc dịch ngược video thành phẩm thành kịch bản và tài liệu sản xuất
Dùng $short-drama-breakdown phân tích phim chuẩn trong 输入/对标/ và đối chiếu chênh lệch nhịp độ với dự án này (cũng có thể dịch ngược trực tiếp video thành 《剧本.md》 chuẩn)

# Khi đã có kịch bản đầy đủ nhiều tập (tùy chọn): nhận diện ranh giới phân tập trước, đọc từng tập và làm tiếp đề cương phân tập
Dùng $short-drama-develop tạo đề cương phân tập từ 输入/剧本完整版.txt; nhận diện cách chia tập trước, đừng nhồi toàn bộ bản thảo vào context

# 1. Tạo dự án mới
Dùng $short-drama khởi tạo một dự án phim ngắn thể loại đô thị vả mặt, khung hình dọc 9:16

# 2. Viết tập 1
Dùng $short-drama-write viết tập 1: anh giao hàng bị quản lý sỉ nhục ở nhà hàng sang trọng, liền lộ thân phận chủ tịch hội đồng quản trị tập đoàn

# 3. Tổng hợp thiết lập hình ảnh, viết prompt và storyboard (có thể làm liên tiếp trong cùng một yêu cầu)
Dùng $short-drama-assets tổng hợp thiết lập nhân vật, bối cảnh và đạo cụ từ tập 1
Khi cần thống nhất phong cách hình ảnh toàn phim, có thể tùy chọn dùng $short-drama để định tông hình ảnh (Lookdev)
Dùng $short-drama-image-prompts viết prompt ảnh tham chiếu cho các nhân vật, bối cảnh và đạo cụ đã chốt
Dùng $short-drama-storyboard chia cảnh cho tập 1 và viết prompt khung hình đầu (first-frame)
Dùng $short-drama-video-prompts viết storyboard từng cảnh thành prompt video (các cảnh ngắn liền kề cùng bối cảnh có thể gộp thành nhóm tạo gộp GROUP-* nếu cần)
# Khi chỉ định mô hình tạo video mục tiêu và yêu cầu nhất quán xuyên cảnh, nêu rõ cách gắn ảnh tham chiếu:
Dùng $short-drama-video-prompts viết prompt video tập 1 theo MiniMax H3; tìm sẵn ảnh nhân vật, bối cảnh, đạo cụ và khung hình đầu của cảnh này trong dự án để gắn làm tham chiếu, thiếu tấm nào thì liệt kê ra, không tự đổi sang text-to-video
# Khi ảnh tham chiếu được tạo ở giao diện ngoài và không đưa vào dự án, yêu cầu kỹ năng viết kế hoạch gắn ảnh từng cảnh:
Dùng $short-drama-video-prompts viết prompt video tập 1 theo MiniMax H3; ảnh tham chiếu tôi tự gắn, viết rõ từng cảnh gắn những tấm nào, thứ tự ra sao, mỗi tấm phụ trách phần nào

# 4. Đưa vào sản xuất sau khi xác nhận rõ ràng (hỗ trợ xác nhận đơn lẻ hoặc cả lô và chạy tiếp từ điểm dừng)
Dùng $short-drama-produce xem trước hàng loạt các tác vụ ảnh, video (gồm cả nhóm gộp GROUP-*), lồng tiếng hoặc nhạc nền đã chốt của tập 1; đợi tôi xác nhận rồi mới thực thi

# 5. Dựng thành phim hoàn chỉnh
Dùng $short-drama-edit dựng các cảnh đã tạo của tập 1 thành phim hoàn chỉnh, ghi rõ lý do chọn điểm vào/ra cho từng đoạn

# 6. Kiểm duyệt theo nhu cầu
Dùng $short-drama-review kiểm duyệt kịch bản và prompt của tập 1
```

Khi bắt đầu từ nguyên tác tiểu thuyết và vòng đầu tiên chỉ cần bàn giao bản thảo chữ:

> Đọc qua `输入/故事.txt`, lọc ra trước các thiết lập cốt lõi không thể sửa, động cơ nhân vật và những điểm bí ẩn cần giấu ở giai đoạn đầu, sau đó đưa ra một phương án chia tập (đừng lấy trực tiếp số chương làm số tập). Vòng này chỉ viết kịch bản tập 1, và chọn ba cảnh then chốt để viết rõ động tác bắt đầu/kết thúc, tư thế tay, vật cầm trên tay và hướng nhìn; trước mắt chỉ giao bản thảo chữ, chưa tạo ảnh, tạo video hay lồng tiếng.

## Xem thử đầu ra

Các đoạn trích dưới đây lấy từ ví dụ trong repo và các lần chạy thử thực tế, phần lược bỏ được ký hiệu là `……`. Xem thêm đối chiếu đánh giá nhanh nguyên tác, bảng hiện thực hóa thiết lập, kết quả đo dựng phim và ghi chép thử nghiệm mô hình tại [Trích đoạn đầu ra thực tế](docs/real-outputs.md).

### Một tập viết ra trông như thế nào

Trong ví dụ công khai [《让你管账号》EP001](examples/creator-first/EP001/), cùng một cảnh sẽ được quản lý theo từng lớp trên bốn tài liệu. Kịch bản chỉ viết hành động kịch và lời thoại:

```markdown
[OS] Người của quân đoàn khác: Quân đoàn Tên Lửa á? Bốn tài khoản, cộng lại chắc được bốn người theo dõi nhỉ.

Trong loa laptop vang lên một tràng cười nhạo. Sau bàn làm việc, Chu Bạc Sâm ngồi thẳng lưng nhìn chằm chằm vào màn hình, mặt căng cứng. Trước bàn, Giang Thần chống hai tay lên mép bàn, bỗng sực tỉnh.
```

`视觉设定.md` (Thiết lập hình ảnh) gắn "khóa liên cảnh" cho trang phục không đổi xuyên suốt các cảnh, "từ khóa cố định" là cụm từ có thể dán nguyên văn vào prompt:

```markdown
- 连戏锁 (Khóa liên cảnh)：LOCK-JIANGCHEN-DRESS《江晨松枝绿常服》(Trang phục thường ngày xanh lá thông của Giang Thần)（镜头：SHOT-EP001-002、SHOT-EP001-003、SHOT-EP001-007、……；
  图片提示词项：IMG-JIANGCHEN-SHEET）· 锁定词 (Từ khóa cố định)：pine-green lapel service jacket
```

`分镜.md` (Storyboard) ghi rõ khung hình đầu/cuối và động cơ chuyển máy của cảnh này; "prompt khung hình đầu" chỉ vẽ khoảnh khắc mở đầu, mang nguyên văn từ khóa cố định vào:

```markdown
## SHOT-EP001-002 · 四个号，四个粉 (Bốn tài khoản, bốn người theo dõi)
- 运镜 (Chuyển máy)：Đẩy máy chậm (dolly in), bắt đầu lúc tiếng cười nhạo lớn nhất, lướt qua mặt sau laptop đẩy về phía sau bàn, dừng ở khuôn mặt căng cứng của Chu Bạc Sâm; tràng cười này nhắm thẳng vào anh ta.
- 起点 (Điểm đầu)：Chu Bạc Sâm ngồi thẳng lưng đối diện laptop, tay phải đặt cạnh cốc trà; Giang Thần úp hai lòng bàn tay chống lên mép bàn kính, ánh mắt lơ đãng.
- 终点 (Điểm cuối)：Khung hình dừng ở gương mặt căng cứng của Chu Bạc Sâm và ánh sáng lạnh từ màn hình; Giang Thần vẫn chống tay lên mép bàn, giữ ở rìa phải khung hình.

### 首帧提示词 (Prompt khung hình đầu)
> 9:16 vertical two-person medium shot in a present-day army arts-troupe office, framed at chest height: Jiangchen, a lean
> young man in a pine-green lapel service jacket, stands mid-ground on frame right …… with both palms flat on the glass and a
> dazed, unfocused look; Zhoubosen, a broad square-faced middle-aged officer, sits bolt upright behind the desk …… facing a
> thin silver laptop whose lid faces the camera, …… his right hand beside a double-walled glass tea tumbler on a dark round
> coaster; …… no text, no logo.
```

`视频提示词.md` (Prompt video) chỉ viết diễn biến hành động và chuyển máy từ điểm đầu đến điểm cuối, copy cả đoạn dán vào giao diện tạo video là dùng được ngay:

```markdown
## MOTION-EP001-002 · 四个号，四个粉
### 可复制提示词 (Prompt có thể sao chép)
> …… Laughter keeps pouring out of the laptop's small speaker. The seated officer's jaw tightens and his back straightens a
> little more. The young man blinks once and his eyes snap into focus. At the loudest point of the laughter, the camera moves
> steadily forward past the back of the laptop and stops when the seated officer's tight face fills the middle of the frame,
> the young man remaining at the right edge. ……
```

Bốn bản gốc: [`剧本.md`](examples/creator-first/EP001/剧本.md) · [`视觉设定.md`](examples/creator-first/EP001/视觉设定.md) · [`分镜.md`](examples/creator-first/EP001/分镜.md) · [`视频提示词.md`](examples/creator-first/EP001/视频提示词.md).

### Thiếu mục và sai lệch sẽ tự động báo lỗi

`creator_markdown_check.py` tuân theo **nguyên tắc cổng mềm (soft-gate)**: chỉ những lỗi máy móc và an toàn chắc chắn 100% (ID tham chiếu chéo bị treo, thiếu đường dẫn, lệch thời lượng, sai cú pháp slot) mới xuất ra `ERROR` ở mức chặn; các vấn đề mang tính gợi ý/heuristic chỉ xuất `WARNING` để nhắc Agent rà soát lại. Thử cố tình sửa sai hai chỗ trong file mẫu — viết nhầm "周薄森" trong mục "出场设定" của SHOT-002 thành "周博森", và đổi thời lượng của MOTION-003 từ 2 giây thành 3 giây — hệ thống sẽ báo lỗi chỉ thẳng vào cảnh có vấn đề và cách sửa:

```text
ERROR: SHOT-EP001-002: 出场设定指向不存在的《视觉设定.md》条目: 人物「周博森」
ERROR: SHOT-EP001-003: 分镜时长 2 秒与视频提示词 3 秒不一致；视频提示词时长必须与分镜一致
```

## Mười hai kỹ năng

Gọi theo nhu cầu từng giai đoạn: nếu chỉ xuất bản thảo chữ thì viết đến giai đoạn mục tiêu rồi bàn giao, bất kỳ bản thảo sẵn có nào cũng có thể gửi kiểm duyệt riêng; truyện tranh tĩnh có thể đi thẳng từ ảnh khung hình đầu và lồng tiếng vào khâu sản xuất và dựng phim.

```mermaid
flowchart LR
    classDef phase fill:#e8f4fd,color:#1a1a2e,stroke:#4a9be8,stroke-width:1px
    classDef final fill:#fce4ec,color:#333,stroke:#e57373,stroke-width:1px

    nva["Phân tích nguyên tác<br/>$short-drama-novel-analyze"]:::phase
    brk["Phân tích đối chiếu<br/>$short-drama-breakdown"]:::phase
    dev["Phát triển câu chuyện<br/>$short-drama-develop"]:::phase
    write["Kịch bản phân tập<br/>$short-drama-write"]:::phase
    assets["Thiết lập hình ảnh<br/>$short-drama-assets"]:::phase
    img["Prompt ảnh<br/>$short-drama-image-prompts"]:::phase
    sb["Storyboard / Khung đầu<br/>$short-drama-storyboard"]:::phase
    vid["Prompt video<br/>$short-drama-video-prompts"]:::phase
    prod["Sản xuất sau xác nhận<br/>$short-drama-produce"]:::phase
    cut["Dựng phim thành phẩm<br/>$short-drama-edit"]:::phase
    rev["Kiểm duyệt<br/>$short-drama-review"]:::final
    pkg["Thành phẩm & Gói bàn giao"]:::final

    nva -.Khi có nguyên tác.-> dev
    brk -.Khi có phim đối chiếu.-> dev
    cut -.Đối chiếu thành phẩm.-> brk
    dev -.Tùy chọn.-> write --> assets
    assets --> img
    assets --> sb --> vid
    img --> prod
    vid --> prod
    prod --> cut --> rev --> pkg
```

| Kỹ năng | Nhiệm vụ |
|---|---|
| `short-drama` | Khởi tạo dự án, điều phối giai đoạn, định tông hình ảnh (Lookdev) và bàn làm việc cục bộ |
| `short-drama-novel-analyze` | Đánh giá nhanh bằng lấy mẫu nguyên tác dài kỳ, lập chỉ mục chương, rà soát từng chương, phân tích mạch truyện/nhịp độ và đề xuất chia tập |
| `short-drama-develop` | Chuyển thể nguyên tác, tách và làm tiếp toàn bộ bản thảo nhiều tập, thiết lập mâu thuẫn cốt lõi, đề cương phân tập, lời đạo diễn và sổ tay hook theo thể loại |
| `short-drama-write` | Mục tiêu cốt truyện từng tập, các nút nhân quả, kịch bản phân tập quay được và định dạng bản thảo sản xuất tại trường quay |
| `short-drama-assets` | Nhân vật & thay đổi trang phục, bối cảnh & hướng đặt máy, biến đổi trạng thái đạo cụ, chất giọng nhân vật và khóa liên cảnh xuyên suốt |
| `short-drama-image-prompts` | Khung hình phong cách định tông (Lookdev), prompt ảnh tham chiếu nhân vật/bối cảnh/đạo cụ và hướng dẫn chỉnh sửa cục bộ (inpainting/edit) |
| `short-drama-storyboard` | Điều phối vị trí đứng theo phân cảnh & chọn góc máy, chuyển từng câu kịch bản thành cảnh quay, mô tả đầu/cuối và prompt khung hình đầu/cuối |
| `short-drama-video-prompts` | Diễn biến hành động từng cảnh, điều phối nhiều người & chuyển hướng nhìn, chuyển máy, âm thanh, tạo gộp nhiều cảnh `GROUP-*`, hướng dẫn quay bù và bảng nhạc nền xuyên cảnh |
| `short-drama-produce` | Xem trước đơn lẻ hoặc cả lô các tác vụ ảnh/video (gồm nhóm gộp `GROUP-*`)/lồng tiếng/nhạc nền, gọi API tạo hàng loạt sau khi xác nhận rõ ràng và hỗ trợ chạy tiếp từ điểm dừng; tích hợp sẵn Seedance, OpenAI GPT Image, MiniMax H3 / Speech / Music |
| `short-drama-edit` | Chọn khoảng dùng được từ cảnh đơn hoặc tư liệu gộp `GROUP-*`, ghi rõ lý do chọn điểm vào/ra, đối chiếu lời thoại, burn phụ đề cứng và chuẩn hóa độ lớn âm thanh, tạo danh sách dựng và phim thành phẩm |
| `short-drama-breakdown` | Phân tích phim đối chiếu theo thời lượng tập, thời lượng cảnh, mật độ thoại, mở đầu và kết tập rồi so sánh độ lệch với dự án hiện tại; hỗ trợ dịch ngược video tham chiếu thành kịch bản, thiết lập và prompt |
| `short-drama-review` | Kiểm duyệt cấu trúc và cốt truyện; đối chiếu với thành phẩm quay/tạo thực tế để rà soát sai lệch thiết lập và prompt rồi đưa ra đề xuất chỉnh sửa |

## Bàn làm việc phim ngắn cục bộ

Khởi chạy bằng một câu trong Agent (Claude Code và Antigravity như bên dưới, Codex viết là `$short-drama dashboard`):

```
/short-drama dashboard
```

<img src="docs/assets/dashboard-zh.png" alt="Giao diện storyboard của bàn làm việc phim ngắn: thanh giai đoạn, bốn chỉ số đối chiếu mục tiêu nhịp độ, thanh nhịp độ tô màu theo thời lượng và cỡ cảnh cùng các thẻ cảnh quay" width="680">

Hỗ trợ nguyên bản macOS, Linux, WSL và Windows. Bàn làm việc mặc định chạy ngầm độc lập (`--detach`), đường dẫn giữ nguyên hiệu lực trong suốt phiên làm việc; có thể dùng `--status` để xem địa chỉ hiện tại và `--stop` để tắt dịch vụ. Dịch vụ chỉ lắng nghe trên máy cục bộ, nội dung dự án không bị tải lên mạng.

Sau khi hoàn tất, có thể dùng `project_tool.py export <project> --out <thư mục ngoài dự án>` để xuất gói bàn giao, gom 5 tài liệu sáng tác hiện có của mỗi tập, `剪辑单.md` và `制作成果/` (Thành phẩm sản xuất) thành một thư mục kèm manifest và checksum (thêm `--no-media` nếu chỉ bàn giao văn bản), và dùng `project_tool.py verify <thư mục đã xuất>` để kiểm tra lại manifest xuất và checksum của các file.

## Câu hỏi thường gặp

### Ảnh tham chiếu được tạo ở công cụ bên ngoài, không bỏ vào thư mục dự án thì có viết được prompt image-to-video không?

Được, đây chính là cách làm mặc định. Khi trong dự án chưa có ảnh sẵn, storyboard sẽ tạo kế hoạch gắn ảnh từng cảnh dựa trên nhân vật, bối cảnh, đạo cụ xuất hiện và khung hình đầu; prompt video vẫn viết theo chuẩn image-to-video như bình thường, ghi rõ mỗi cảnh gắn những tấm ảnh nào, theo thứ tự nào và mỗi tấm phụ trách phần nào. Chỉ khi muốn bộ công cụ gọi API tạo trực tiếp thì mới cần đặt ảnh thật vào trong dự án. Xem chi tiết tại [Hướng dẫn toàn bộ quy trình sáng tác truyện tranh chuyển động](docs/comic-drama-workflow.md).

### Nếu quá trình tạo video bị gián đoạn sau khi đã gửi lệnh thì có cần gửi lại không?

Hãy tìm lại tác vụ cũ trước để tránh bị trừ tiền hai lần. Interface tạo media tích hợp sẵn sẽ lưu ngay ID tác vụ của nền tảng về máy cục bộ ngay khi nhận được; sau khi bị gián đoạn, hãy yêu cầu `$short-drama-produce` chạy `audit` để định vị các tác vụ chưa hoàn thành, rồi dùng `collect` để lấy lại kết quả đã có. Chỉ sau khi xác nhận tác vụ cũ đã thất bại ở phía nền tảng và không thể lấy kết quả thì mới xem trước, xác nhận và gửi lại. Xem chi tiết tại [Sản xuất sau khi xác nhận](skills/short-drama-produce/SKILL.md).

### Có cần GPU cục bộ không? Tạo ảnh và tạo video tính phí thế nào?

Không cần GPU. Kịch bản, storyboard và prompt do chính mô hình Coding Agent bạn đang dùng thực hiện; các script cục bộ chỉ phụ trách lập chỉ mục, kiểm tra hợp lệ, bàn giao tác vụ và render dựng phim (dựng phim thành phẩm cần máy cài sẵn `ffmpeg` / `ffprobe`). Việc tạo media sử dụng khóa API nền tảng bạn cấu hình bên ngoài dự án để gọi API tương ứng, tính phí theo nền tảng đó, và mỗi lô tác vụ đều phải được xem trước và xác nhận rồi mới thực thi.

### Truyện tranh tĩnh (chuyển cảnh keyframe + lồng tiếng) có cần viết prompt video không?

Không cần. Khung hình đầu của storyboard và prompt ảnh có thể đi thẳng vào khâu xem trước sản xuất và dựng lồng tiếng, bỏ qua bước prompt video. Xem cách nối quy trình đầy đủ tại [Hướng dẫn toàn bộ quy trình sáng tác truyện tranh chuyển động](docs/comic-drama-workflow.md).

### Cần làm gì sau khi nâng cấp lên phiên bản mới?

Chạy lại đúng lệnh cài đặt ban đầu để cập nhật kỹ năng. Nếu dự án cũ đi qua các thay đổi về trường dữ liệu hoặc quy tắc kiểm tra, hãy sửa lại tài liệu theo hướng dẫn nâng cấp trong [CHANGELOG.md](CHANGELOG.md), sau đó chạy `creator_markdown_check.py` cho từng tập (với các tập đã dựng phim thì chạy thêm `edit_tool.py check`) để đối chiếu là xong.

## Lời cảm ơn

<https://linux.do>

## Các dự án của ZenStory AI

Dự án này được duy trì bởi [ZenStory AI](https://zenstory.ai/zh) — bộ công cụ mã nguồn mở phục vụ sáng tác, chuyển thể và sản xuất nội dung AI (Tổ chức GitHub: [zenstory-ai](https://github.com/zenstory-ai)). Các dự án cùng tổ chức:

| Dự án | Công dụng |
| --- | --- |
| [oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) | Bộ kỹ năng viết tiểu thuyết mạng: quét bảng xếp hạng, phân tích truyện, đề cương lớn/chi tiết, viết truyện dài/ngắn, theo dõi phục bút, khử "mùi AI" và tạo ảnh bìa |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Bộ kỹ năng sản xuất phim ngắn AI & truyện tranh chuyển động: phân tích nguyên tác & đối chiếu, kịch bản, thiết lập hình ảnh, storyboard, prompt ảnh/video, sản xuất sau xác nhận và dựng phim thành phẩm (kho này) |
| [novel-to-game](https://github.com/zenstory-ai/novel-to-game) | Bộ kỹ năng chuyển thể tiểu thuyết thành game: đọc hiểu tách truyện, thiết kế gameplay & mỹ thuật, build code và kiểm thử mù, hỗ trợ web, game phim tương tác và mini-game WeChat/Douyin/TapTap |
| [video-recap-skills](https://github.com/zenstory-ai/video-recap-skills) | Bộ kỹ năng thuyết minh/tóm tắt video AI: tự động cắt cảnh, xem hình viết lời bình, lồng tiếng hòa âm ghép phụ đề cứng thành phim, hỗ trợ xuất bản nháp Jianying / CapCut |
| [oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) | Plugin cộng đồng DeepSeek Harness: tích hợp bốn bàn làm việc trực quan cho viết tiểu thuyết mạng, phim ngắn/motion comic, chuyển thể tiểu thuyết thành game và thuyết minh video |
| [zenstory](https://github.com/zenstory-ai/zenstory) | Bàn làm việc web sáng tác tiểu thuyết & phim ngắn AI theo kiểu trò chuyện ([app.zenstory.ai](https://app.zenstory.ai)) |
