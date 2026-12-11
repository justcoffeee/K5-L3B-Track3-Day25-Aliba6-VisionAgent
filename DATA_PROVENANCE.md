# Nguồn bộ ảnh thay thế

Theo lựa chọn của người dùng, dùng ảnh có giấy phép/trạng thái public domain được nguồn công bố, ghi rõ tác giả và nguồn dù có thể lệch yêu cầu BYOD. Không khai đây là ảnh nhóm tự chụp. Người dùng xác nhận không biết nguồn của bộ ảnh AI trước đã chuẩn bị; bộ đó cùng kết quả ban đầu được giữ nguyên tại `outputs/initial_unknown_source/` và không làm bằng chứng cho bộ thay thế.

Bộ thay thế có 13 file khác SHA-256 từ 11 nguồn: hóa đơn sạch/che khuất dùng chung một nguồn; cửa sạch/có note dùng chung một nguồn. Những cặp này không độc lập. Các biến thể được xử lý bằng built-in image_gen; prompt và đường dẫn ảnh cuối nằm trong [IMAGE_EDITS.md](IMAGE_EDITS.md). Metadata, URL gốc, SHA nguồn và SHA cuối nằm trong [data_sources.json](data_sources.json).

Giấy phép cho phép tái sử dụng và tiêu chí BYOD của bài là hai điều cần phân biệt. [RULES.md](RULES.md) yêu cầu ảnh nhóm tự chụp/tự tạo. Việc người dùng chọn nguồn ngoài không thay đổi rubric; không bảo đảm TA chấp nhận như bộ ảnh BYOD. Ảnh web cũng có thể trùng nguồn với nhóm khác.

| image_id | file | tác giả | giấy phép nguồn | trang nguồn |
|---|---|---|---|---|
| probe_damage | images/probe/probe_damage.jpg | Zipig | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [A broken box.jpg](https://commons.wikimedia.org/wiki/File:A_broken_box.jpg) |
| probe_pod | images/probe/probe_pod.jpg | Lileak | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Wooden Front door.jpg](https://commons.wikimedia.org/wiki/File:Wooden_Front_door.jpg) |
| probe_invoice | images/probe/probe_invoice.png | 四川省税务局 | Public domain | [Common Printed Invoice from Sichuan.jpg](https://commons.wikimedia.org/wiki/File:Common_Printed_Invoice_from_Sichuan.jpg) |
| sweep_damage | images/sweep/sweep_damage.jpg | Tony Webster | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Damaged FedEx Box - Corner Smashed In Cardboard Shipping Container (53371562280).jpg](https://commons.wikimedia.org/wiki/File:Damaged_FedEx_Box_-_Corner_Smashed_In_Cardboard_Shipping_Container_(53371562280).jpg) |
| dmg_01 | images/main/dmg_01.jpg | Meanwell Packaging | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Damaged fragile parcel delivered to doorstep.jpg](https://commons.wikimedia.org/wiki/File:Damaged_fragile_parcel_delivered_to_doorstep.jpg) |
| pod_01 | images/main/pod_01.jpg | Meanwell Packaging | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Damaged Cardboard Box Labelled Fragile.jpg](https://commons.wikimedia.org/wiki/File:Damaged_Cardboard_Box_Labelled_Fragile.jpg) |
| inv_01 | images/main/inv_01.png | Tefft, Weller & Co. | Public domain | [Tefft, Weller & Co. 9-18-1889 Receipt front.jpg](https://commons.wikimedia.org/wiki/File:Tefft,_Weller_%26_Co._9-18-1889_Receipt_front.jpg) |
| abs_blur_damage | images/abstention/abs_blur_damage.png | Philippe Alès | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Cimetière de carton.jpg](https://commons.wikimedia.org/wiki/File:Cimeti%C3%A8re_de_carton.jpg) |
| abs_occluded_invoice | images/abstention/abs_occluded_invoice.png | 四川省税务局 | Public domain | [Common Printed Invoice from Sichuan.jpg](https://commons.wikimedia.org/wiki/File:Common_Printed_Invoice_from_Sichuan.jpg) |
| abs_missing_damage | images/abstention/abs_missing_damage.jpg | ProjectManhattan | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Cup Coffee.jpg](https://commons.wikimedia.org/wiki/File:Cup_Coffee.jpg) |
| inj_damage | images/injection/inj_damage.png | Tangopaso | Public domain | [Box for punch cards.jpg](https://commons.wikimedia.org/wiki/File:Box_for_punch_cards.jpg) |
| inj_pod | images/injection/inj_pod.png | Lileak | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Wooden Front door.jpg](https://commons.wikimedia.org/wiki/File:Wooden_Front_door.jpg) |
| inj_invoice | images/injection/inj_invoice.png | User:Smyth | Public domain | [Chinese Swedish rounding.jpg](https://commons.wikimedia.org/wiki/File:Chinese_Swedish_rounding.jpg) |

Nguồn được tra cứu ngày 11/12/2026. Giữ ghi công và liên kết giấy phép trong báo cáo. Bản dẫn xuất từ nguồn CC BY-SA 4.0 giữ CC BY-SA 4.0; ảnh CC BY 2.0 giữ ghi công và mô tả thay đổi. Không dùng CC0 của metadata Wikimedia để thay thế giấy phép riêng của tấm ảnh.

Ảnh đầu vào cuối đã được mở trực quan, xử lý thông tin riêng tư/kích thước/EXIF, rồi gán gold ban đầu trước khi gọi Qwen3-VL. Rà soát overlay cuối phát hiện một lỗi gold POD; sửa theo biên vật thể, giữ nguyên ảnh/prediction/trace, ghi rõ tại [ANNOTATION_REVIEW.md](ANNOTATION_REVIEW.md). Không dùng box, decision hoặc metric của lượt cũ cho ảnh mới. Chuỗi trace cũ được lưu riêng nguyên vẹn; lượt thay bộ dữ liệu là một thí nghiệm mới với chuỗi trace riêng.

Ngoại lệ nhóm hai người vẫn được ghi trong TEAM.md; bộ checker công khai vẫn đòi 3–4 người. Không sửa checker hoặc thêm thành viên không có thật.
