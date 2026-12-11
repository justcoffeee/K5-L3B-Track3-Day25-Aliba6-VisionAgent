# Rà soát nhãn POD trước khi chốt bài

Khi mở overlay cuối, phát hiện box gold `pod_01` khoanh dư phần bậc đá dưới kiện hàng. Mở lại ảnh sạch `submission/images/main/pod_01.jpg` (2048 × 1366) xác nhận đáy kiện hàng ở khoảng y=843 pixel, trong khi box cũ kéo tới khoảng y=1020. Sửa theo biên vật thể nhìn thấy, không tối ưu box theo IoU hoặc thay đầu ra model.

| Trường | Trước rà soát | Sau rà soát |
|---|---|---|
| Gold box norm1000 | `[305, 218, 650, 747]` | `[313, 220, 664, 617]` |
| IoU của prediction POD giữ nguyên | 0.6998 | 0.9769 |
| mIoU main | 0.8036 | 0.8960 |
| Decision Accuracy | 3/3 | 3/3 |
| Strict Joint Pass | 3/3 | 3/3 |

Chỉ nhãn gold và phần giải thích nhãn thay đổi; file ảnh, claim/evidence_hint, predictions và raw trace giữ nguyên. Không cần gọi lại model vì sửa nhãn đánh giá không thay đầu vào model. Đã vẽ lại overlay và tính lại báo cáo từ gold đã sửa. Không đổi gold sweep hoặc probe theo các box dự đoán chưa tốt.

SHA-256 của raw trace trước/sau (không đổi): `14738dbeb9e1ee3ca16f3c24aa5b78abad9093cade45fc9ef74b6f9277602531`.

Bản gold trước rà soát giữ nguyên tại `outputs/licensed_metrics/gold_before_manual_review.jsonl`. Đây là sửa lỗi annotation phát hiện sau khi chạy; không khai rằng mọi nhãn cuối đều được chốt trước khi nhìn output. Các nhãn ban đầu đã được gán trước lời gọi model trên bộ mới.
