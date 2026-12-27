# Hướng dẫn cài đặt STEMMate trên Windows

**[Tải bộ cài STEMMate 0.2.0 cho Windows](https://github.com/NghiDuong187/stemmate-tai-ve/releases/download/v0.2.0/STEMMate-0.2.0-Windows-CaiDat.exe)** (146 MB) · [Hướng dẫn bản PDF](https://github.com/NghiDuong187/stemmate-tai-ve/releases/download/v0.2.0/HUONG-DAN-CAI-DAT.pdf)

SHA-256 của bộ cài: `32dac37e426dc9d38841624ad02f5ac0111b2538c687c8824efb83567046f676`

STEMMate là trợ giảng STEM cho trường tiểu học: học sinh hỏi, hệ thống trả lời dựa trên tài liệu giáo viên đã duyệt và chuyển câu khó cho giáo viên. Toàn bộ máy chủ chạy trên máy tính của bạn.

Bạn chỉ cần tải **một file**: `STEMMate-0.2.0-Windows-CaiDat.exe`. Không cần cài Python, Node hay tải mã nguồn.

> **Đây là bản thử nghiệm.** Chỉ dùng dữ liệu hư cấu, không nhập thông tin thật của học sinh.

## 1. Máy cần có gì

| Yêu cầu | Chi tiết |
| --- | --- |
| Hệ điều hành | Windows 10 (22H2) hoặc Windows 11, bản 64-bit |
| Bộ nhớ | RAM từ 8 GB |
| Ổ đĩa | Trống ít nhất 6 GB (STEMMate khoảng 1 GB, cơ sở dữ liệu khoảng 0,7 GB, phần còn lại cho Docker) |
| Ảo hóa | Đã bật trong BIOS/UEFI. Kiểm tra: **Task Manager → Performance → CPU**, dòng **Virtualization** phải là **Enabled** |
| Mạng | Cần Internet khi cài, ở lần mở đầu tiên và mỗi khi trợ giảng trả lời |
| Phần mềm | Docker Desktop (bước 1) |
| Tài khoản | Một tài khoản Google để lấy khóa AI (bước 4) |

## 2. Cài đặt

### Bước 1. Cài Docker Desktop

1. Tải tại <https://www.docker.com/products/docker-desktop/>, chọn **Download for Windows – AMD64**.
2. Chạy file vừa tải và giữ các lựa chọn mặc định. Khởi động lại máy nếu được yêu cầu.
3. Mở **Docker Desktop** một lần và chấp nhận điều khoản. Có thể bỏ qua phần đăng nhập. Đợi góc dưới bên trái hiện **Engine running**.

Docker Desktop miễn phí cho cá nhân, giáo dục và doanh nghiệp nhỏ. Đọc điều khoản của Docker nếu bạn thuộc nhóm khác.

### Bước 2. Tải và cài STEMMate

1. Tải file [`STEMMate-0.2.0-Windows-CaiDat.exe`](https://github.com/NghiDuong187/stemmate-tai-ve/releases/download/v0.2.0/STEMMate-0.2.0-Windows-CaiDat.exe).
2. Chạy file. Bản thử nghiệm chưa được ký số nên Windows có thể hiện **Windows protected your PC**. Bấm **More info → Run anyway** (**Thông tin thêm → Vẫn chạy**).
3. Giữ thư mục mặc định, bấm **Install**, rồi **Finish**.

Muốn chắc file tải về còn nguyên vẹn, chạy lệnh dưới đây trong PowerShell và so kết quả với mã SHA-256 ở đầu trang này:

```powershell
Get-FileHash "$HOME\Downloads\STEMMate-*-CaiDat.exe"
```

### Bước 3. Mở lần đầu và tạo trường

App tự tạo mật khẩu ngẫu nhiên, bật cơ sở dữ liệu và khởi động máy chủ. Lần đầu mất vài phút vì Docker phải tải cơ sở dữ liệu. Sau đó form **Thiết lập lần đầu** hiện ra:

![Form thiết lập lần đầu](anh/thiet-lap-lan-dau.png)

| Ô | Điền gì |
| --- | --- |
| Tên đơn vị, Tên trường | Tên trường của bạn |
| Mã đơn vị | Chữ thường không dấu, số và dấu gạch ngang, ví dụ `th-hoa-sen`. **Mọi người dùng mã này khi đăng nhập** |
| Email quản trị | Dùng để đăng nhập; app không gửi thư tới địa chỉ này |
| Mật khẩu | Từ 12 đến 128 ký tự. Ghi lại cẩn thận: bản này chưa có chức năng quên mật khẩu |

### Bước 4. Nhập khóa AI (Gemini)

Cửa sổ này tự mở sau khi tạo trường. Mở lại bằng menu **STEMMate → Khóa AI (Gemini)…**

![Cửa sổ nhập khóa AI](anh/khoa-ai.png)

1. Bấm **Lấy khóa ở Google AI Studio**, đăng nhập Google, chọn **Create API key** rồi sao chép khóa.
2. Dán vào ô **Khóa Gemini API** và bấm **Kiểm tra và lưu**.

Khi chưa có khóa, bạn vẫn đăng nhập, tạo lớp và soạn tài liệu được, nhưng chưa xuất bản được tài liệu và mọi câu hỏi được chuyển cho giáo viên. Google có thể giới hạn số lượt miễn phí hoặc tính phí khi dùng nhiều.

> **Chưa dùng với học sinh thật.** [Điều khoản Gemini API](https://ai.google.dev/gemini-api/terms) không cho phép dùng trong dịch vụ hướng tới người dưới 18 tuổi. Chỉ để người lớn đóng vai học sinh khi thử, cho đến khi nhà trường có thỏa thuận phù hợp với nhà cung cấp AI.

## 3. Dùng thử từ đầu đến cuối

1. **Tạo lớp.** Đăng nhập bằng tài khoản quản trị, vào **Cây tổ chức**, chọn trường rồi bấm **Tạo đơn vị con** để tạo khối (ví dụ `Khối 4`). Chọn khối đó và làm tương tự để tạo lớp (ví dụ `Lớp 4A`).
2. **Tạo giáo viên.** Mở menu **STEMMate → Thêm tài khoản…**, chọn **Giáo viên** và nhập đúng tên lớp phụ trách. Người mới nên tự gõ mật khẩu của mình. Quản trị viên nhập mật khẩu của mình ở phần xác nhận.

   ![Cửa sổ thêm tài khoản](anh/them-tai-khoan.png)

3. **Soạn tài liệu.** Đăng nhập bằng tài khoản giáo viên, vào **Học liệu**, bấm **Thêm bài học**, rồi **Tạo học liệu mới**. Nhập nội dung, bấm **Tạo bản nháp đầu tiên**, rồi **Gửi duyệt**. Với tài liệu có sẵn, dùng **Tạo bản nháp từ tệp PDF, DOCX hoặc TXT**.
4. **Xuất bản.** Đăng nhập bằng tài khoản quản trị, vào **Học liệu**, bấm **Mở biên tập** ở tài liệu đang chờ duyệt, rồi **Xuất bản học liệu**. Người xuất bản phải khác người soạn. Nếu quản trị viên tự soạn, hãy tạo thêm một tài khoản **Quản trị** để duyệt.
5. **Thêm học sinh.** Đăng nhập lại bằng tài khoản giáo viên, vào **Giáo viên → Học sinh → Thêm học sinh**. Dùng biệt danh, không dùng họ tên thật. Mã PIN dễ đoán như `1234` hay `0000` sẽ bị từ chối.
6. **Mở tiết học.** Ở tab **Tiết học**, chọn bài, bấm **Bắt đầu tiết**, **Tạo liên kết vào lớp**, rồi **Sao chép liên kết**.
7. **Học sinh hỏi.** Mở liên kết trong trình duyệt, chọn biệt danh, nhập PIN và đặt câu hỏi. Câu trả lời có kèm nguồn. Câu ngoài bài học được chuyển vào mục **Cần hỗ trợ** của giáo viên.

![Học sinh hỏi và nhận câu trả lời có nguồn](anh/hoc-sinh-hoi.png)

### Cho thiết bị khác truy cập

Địa chỉ `http://127.0.0.1:47800` chỉ mở được trên chính máy cài STEMMate. Để dùng điện thoại hoặc máy khác:

1. Mở menu **Chia sẻ → Tạo link truy cập online…** (`Ctrl+Shift+L`), tích ô xác nhận rồi bấm **Tạo link chia sẻ**.
2. **Giáo viên mở link `https://….trycloudflare.com` đó bằng trình duyệt, đăng nhập và tạo liên kết vào lớp ở đó.** Liên kết tạo trong cửa sổ app chỉ dùng được trên máy này.

Ai có link đều mở được trang đăng nhập. Link chỉ hoạt động khi app đang mở, và mỗi lần tạo là một link mới.

## 4. Thông số cấu hình

Mọi thông số nằm trong một file: `%LOCALAPPDATA%\STEMMate\stack\.env`. App đã điền sẵn, nên bình thường bạn **không cần sửa**.

Cách sửa:

1. Mở menu **STEMMate → Mở file cấu hình (.env)**.
2. Sửa giá trị sau dấu `=`, không thêm dấu cách, rồi lưu.
3. Chọn **STEMMate → Khởi động lại dịch vụ**. Riêng khi đổi cổng, hãy thoát hẳn app rồi mở lại.

File này chứa mật khẩu và khóa AI. **Không gửi file cho ai.**

### Trợ giảng AI

| Thông số | Mặc định | Ý nghĩa và khi nào nên đổi |
| --- | --- | --- |
| `GEMINI_API_KEY` | trống | Khóa Gemini. Nên nhập qua cửa sổ **Khóa AI** vì có bước kiểm tra |
| `QA_GATEWAY` | `gemini` | Nhà cung cấp AI. Giữ nguyên: giá trị `fake` chỉ dành cho lập trình viên và làm máy chủ không khởi động |
| `QA_GEMINI_MODEL` | `gemini-3.1-flash-lite` | Mô hình viết câu trả lời |
| `QA_GEMINI_TIMEOUT_S` | `10` | Số giây chờ Gemini cho mỗi lần gọi (tối đa 60). Tăng nếu mạng chậm |
| `QA_GEMINI_MAX_RETRIES` | `1` | Số lần thử lại khi Gemini lỗi (0–3) |
| `QA_GEMINI_THINKING_LEVEL` | trống | Đặt `low` để trả lời nhanh hơn |
| `QA_GEMINI_HEDGE_AFTER_S` | `0` | Gửi thêm một yêu cầu dự phòng nếu sau từng này giây chưa có trả lời; `0` là tắt. Tốn thêm lượt gọi |
| `QA_GEMINI_DEADLINE_S` | `0` | Tổng thời gian chờ tối đa khi bật yêu cầu dự phòng; quá hạn thì chuyển câu hỏi cho giáo viên |
| `QA_CACHE_TTL_S` | `604800` | Số giây nhớ câu trả lời cho câu hỏi trùng (7 ngày); `0` là tắt |

### Độ chặt khi trả lời

| Thông số | Mặc định | Ý nghĩa và khi nào nên đổi |
| --- | --- | --- |
| `QA_TOP_K` | `4` | Số đoạn tài liệu đưa cho AI ở mỗi câu hỏi (1–20) |
| `QA_CANDIDATES` | `20` | Số đoạn được xét trước khi chọn (1–200) |
| `QA_MIN_EVIDENCE` | `0.35` | Dưới mức này, câu hỏi bị coi là ngoài bài học (0–1) |
| `QA_ANSWER_EVIDENCE` | `0.6` | Từ mức này trở lên, AI mới được trả lời (0–1). Tăng để chặt hơn; giảm sẽ dễ trả lời sai hơn |
| `QA_FAQ_MIN_SIM` | `0.92` | Độ giống cần có để dùng lại câu trả lời FAQ đã duyệt (0–1) |
| `QA_GROUNDED_MIN_OVERLAP` | `0.5` | Mức trùng khớp tối thiểu giữa câu trả lời và nguồn (0–1) |
| `QA_GROUNDED_MAX_NOVEL` | `0` | Số từ được phép có trong câu trả lời mà không có trong nguồn. Nên giữ `0` |

### Tải tài liệu lên

| Thông số | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `CONTENT_MAX_UPLOAD_BYTES` | `10485760` | Dung lượng tệp tối đa, tính bằng byte (10 MB) |
| `CONTENT_MAX_PDF_PAGES` | `300` | Số trang PDF tối đa |
| `CONTENT_EXTRACTION_TIMEOUT_S` | `20` | Số giây tối đa để đọc một tệp (tối đa 300). Tăng nếu tệp lớn bị báo quá thời gian |
| `CONTENT_CHUNK_CHARS` | `800` | Độ dài mỗi đoạn khi tách tài liệu, tính bằng ký tự. Chỉ áp dụng cho tài liệu xuất bản sau khi đổi |
| `CONTENT_CHUNK_OVERLAP` | `100` | Số ký tự lặp lại giữa hai đoạn liền nhau |

### Cổng mạng

App tự chọn cổng khác nếu cổng mặc định đang bận ở lần chạy đầu.

| Thông số | Mặc định | Dùng cho |
| --- | --- | --- |
| `API_PORT` | `8000` | Máy chủ STEMMate |
| `POSTGRES_PORT` | `5432` | Cơ sở dữ liệu. Khi đổi, sửa cả số cổng trong `DATABASE_URL` và `MIGRATION_DATABASE_URL` |
| `REDIS_PORT` | `6379` | Bộ đếm giới hạn đăng nhập. Khi đổi, sửa cả `REDIS_URL` |
| `MQTT_PORT` | `8883` | Dành cho robot; bản Windows chưa dùng |

Giao diện dùng cổng `47800`. Đổi bằng mục `uiPort` trong `%APPDATA%\STEMMate\settings.json`.

### Không được sửa

| Thông số | Vì sao |
| --- | --- |
| `POSTGRES_PASSWORD`, `STEMMATE_APP_PASSWORD`, `DATABASE_URL`, `MIGRATION_DATABASE_URL` | Phải khớp với mật khẩu đã lưu trong cơ sở dữ liệu. Chỉ sửa số cổng khi cần |
| `CONTENT_ACTOR_SECRET` | Đã đăng ký trong cơ sở dữ liệu. Đổi là không soạn hay xuất bản được nữa |
| `COMPOSE_PROJECT_NAME` | Tên kho dữ liệu của máy này. Đổi là app mở một cơ sở dữ liệu trống |
| `EMBED_DIM`, `QA_GEMINI_EMBED_MODEL`, `QA_GEMINI_EMBEDDING_VERSION` | Quyết định cách lập chỉ mục tài liệu đã xuất bản |
| `TRUSTED_PROXIES`, `RUNTIME_DB_ROLE` | Bảo vệ đăng nhập và phân tách dữ liệu giữa các đơn vị |

`JWT_SECRET` đổi được nhưng mọi người sẽ phải đăng nhập lại.

## 5. Dữ liệu, sao lưu, cập nhật, gỡ bỏ

| Nội dung | Vị trí |
| --- | --- |
| Cấu hình | `%LOCALAPPDATA%\STEMMate\stack\.env` |
| Nhật ký | `%APPDATA%\STEMMate\logs\stemmate.log` |
| Dữ liệu trường, lớp, tài liệu | Docker volume `stemmate-portable-…_postgres-data` |

**Sao lưu** (app đang mở, chạy trong PowerShell). File được lưu vào thư mục Documents:

```powershell
cd "$env:LOCALAPPDATA\STEMMate\stack"
docker compose exec -T postgres pg_dump -U stemmate -d stemmate -Fc -f /tmp/stemmate.dump
docker compose cp postgres:/tmp/stemmate.dump "$HOME\Documents\stemmate.dump"
```

**Khôi phục** trên chính máy đó. Lệnh này thay toàn bộ dữ liệu hiện tại bằng bản sao lưu:

```powershell
cd "$env:LOCALAPPDATA\STEMMate\stack"
docker compose cp "$HOME\Documents\stemmate.dump" postgres:/tmp/stemmate.dump
docker compose exec -T postgres pg_restore -U stemmate -d stemmate --clean --if-exists --single-transaction /tmp/stemmate.dump
```

**Cập nhật:** thoát app rồi chạy file cài của bản mới. Dữ liệu và cấu hình được giữ nguyên. Nên sao lưu trước.

**Gỡ bỏ:** vào **Settings → Apps → STEMMate → Uninstall**. Dữ liệu vẫn còn để cài lại. Muốn xóa hẳn, mở **Docker Desktop → Volumes**, xóa volume có tên bắt đầu bằng `stemmate-portable-`, rồi xóa thư mục `%LOCALAPPDATA%\STEMMate`. Sau bước này không khôi phục lại được.

## 6. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| Báo máy chưa có Docker Desktop | Bấm **Tải Docker Desktop**, cài đặt, mở Docker một lần rồi bấm **Thử lại** |
| Docker không sẵn sàng sau 3 phút | Mở Docker Desktop và đợi **Engine running**. Nếu Docker báo lỗi ảo hóa hoặc WSL, bật ảo hóa trong BIOS, chạy `wsl --update` trong PowerShell rồi khởi động lại máy |
| Dừng lâu ở bước **Bật cơ sở dữ liệu** | Lần đầu Docker đang tải dữ liệu. Kiểm tra Internet và dung lượng ổ đĩa |
| Không khởi động được máy chủ sau khi sửa `.env` | Mở thư mục `%LOCALAPPDATA%\STEMMate\stack` và so lại với file `.env.bak-…` nếu có, hoặc hoàn tác phần vừa sửa |
| Google từ chối khóa AI | Sao chép lại toàn bộ khóa trong Google AI Studio |
| Không xuất bản được tài liệu | Kiểm tra khóa AI và Internet. Nếu báo quy tắc hai người, hãy đăng nhập bằng người khác với người soạn |
| Trợ giảng không trả lời câu có trong bài | Kiểm tra tài liệu đã ở trạng thái **Đã xuất bản**, đúng lớp và đúng bài đang dạy |
| Giáo viên không thấy nút **Thêm học sinh** hoặc **Bắt đầu tiết** | Tài khoản chưa được gán đúng lớp. Tạo tài khoản giáo viên và nhập đúng tên lớp |
| Đăng nhập báo tạm khóa | Đợi 15 phút rồi thử lại. Nếu tiếp tục sai, thời gian khóa tăng gấp đôi mỗi lần |
| Lỗi khác | Mở menu **STEMMate → Mở nhật ký** và gửi file đó cho người hỗ trợ |

## 7. Bản này chưa có

- Kết nối robot và thiết bị đặt bàn, hỏi đáp bằng giọng nói thật.
- Màn hình quản lý người dùng: chưa sửa, khóa hay gán thêm lớp cho tài khoản đã tạo. Hãy tạo các lớp trước, rồi nhập đủ lớp khi tạo giáo viên.
- Tự đổi mật khẩu và quên mật khẩu.
- Chữ ký số cho bộ cài và tự động cập nhật.
