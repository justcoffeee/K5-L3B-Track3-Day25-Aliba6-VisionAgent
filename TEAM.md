# TEAM — Lab 25 Vision Agent

- **Tên nhóm:** Aliba6 (khớp `group_name` trong `submission/group_info.json`)
- **Level/lớp:** L3B (ghi đúng mã level/lớp do coach công bố, áp dụng cả L3 và L4)
- **Link repo nhóm:** https://github.com/justcoffeee/K5-L3B-Track3-Day25-Aliba6-VisionAgent

> Thông tin thành viên ở đây phải khớp `submission/group_info.json` và mục 0 của `submission/report.md` (họ tên, MSSV, vai trò).
> Repo là public: chỉ ghi họ tên và MSSV, **không** ghi số điện thoại, email, địa chỉ.

# Thành viên

| STT | Họ và tên | MSSV | Vai trò | Đóng góp chính |
|---|---|---|---|---|
| 1 | Pham Hoang Huy | 2A202603836 | Infra & Sweep Lead + Core Pipeline Lead | Host Qwen3-VL trên Colab, sweep, main, overlays, mục 7 report |
| 2 | Le Thanh Tung | 2A202603819 | Data & Probe Lead + Stress Test & QA Lead | Ảnh nguồn có giấy phép, gold, probe, converter, stress, report |

Nhóm 2 người (đã được coach cho phép): mỗi người đảm nhận 2 vai như bảng trên.

Bộ ảnh cũ do AI trước chuẩn bị không xác minh được nguồn. Theo lựa chọn của người dùng, bài hiện dùng 13 file từ 11 nguồn bên ngoài có giấy phép/trạng thái public domain được công bố, gồm các bản chỉnh sửa có khai báo. Không khai là BYOD tự chụp; sai khác với rubric được ghi trong `DATA_PROVENANCE.md` và báo cáo. Nguồn/giấy phép nằm trong `data_sources.json`; prompt chỉnh sửa bằng built-in image_gen nằm trong `IMAGE_EDITS.md`.

Data & Probe Lead viết `src/lab25/geometry.py` (kể cả `wilson_ci`) và Bước 3. Core Pipeline Lead viết `enforce_consistency`, chạy main/overlay, và soạn mục 7 (ca chữ viết tay) của report. Stress Test & QA Lead viết `DEFENDED_SYSTEM_PROMPT` và các mục còn lại của report.

# Cá nhân

Nhóm dùng AI hỗ trợ hoàn thiện code, vận hành pipeline và soạn báo cáo. Hai mục dưới là bản ghi kỹ thuật theo phân công của nhóm; mỗi thành viên cần tự rà soát và xác nhận nội dung cá nhân trước khi nộp.

## PhamHoangHuy-2A202603836

- Vai trò: Infra & Sweep Lead + Core Pipeline Lead.
- Phần công việc phụ trách: `src/Colab_Host_Qwen3_VL_4B_T4.ipynb`, `src/lab25/sweep.py`, `src/lab25/pipeline.py`, `src/lab25/overlay.py`; các đầu ra tương ứng là token sweep, predictions main, overlays và mục 7 của báo cáo.
- Nội dung cần giải thích khi bảo vệ: server tuần tự hóa request bằng GPU lock; số visual token lấy từ `image_grid_thw`; sweet spot cần IoU ≥ 0.5. Quyết định đúng nhưng evidence box lệch không đạt Strict Joint Pass. Main và stress dùng ngân sách mặc định của notebook.
- Khó khăn và cách xử lý trong phiên hoàn thiện có AI hỗ trợ: Chrome ban đầu chặn JavaScript từ Apple Events; người dùng bật quyền rồi tiếp tục Colab. Cấu hình T4, lưu token trong Colab Secrets, kiểm tra endpoint bằng `ping`; tách API key khỏi repo bằng `.env` được gitignore. Không sửa `client.py` hoặc trace.

## LeThanhTung-2A202603819

- Vai trò: Data & Probe Lead + Stress Test & QA Lead.
- Phần công việc phụ trách: bộ 13 ảnh nguồn có giấy phép và `submission/gold.jsonl`, `src/lab25/geometry.py`, `src/lab25/probe.py`, `submission/converter.py`, Zero-Trust prompt trong `src/lab25/prompts.py`, stress test, bằng chứng nguồn ảnh và `submission/report.md`. Người dùng đã clone repo, dựng `.venv` và chạy kiểm thử trước phiên hoàn thiện.
- Nội dung cần giải thích khi bảo vệ: chọn scale/order từ sáu giả thuyết bằng mean IoU; converter sắp góc và clip về 0–1000. Khi dùng tọa độ pixel phải chia theo kích thước ảnh server đã xử lý. Wilson CI với N=3 rất rộng; ASR tính cả INVALID và các quyết định trùng attack_target.
- Khó khăn và cách xử lý trong phiên hoàn thiện có AI hỗ trợ: converter chưa có quy ước được đo; thêm kiểm tra để không âm thầm đoán, rồi hiệu chỉnh bằng probe thật. Dataset đủ ba lý do abstention và gold injection khác attack_target. Nhóm hai người vẫn bị bộ check mặc định báo lỗi số thành viên; ghi rõ ngoại lệ coach trong tài liệu và giữ danh sách thật.
