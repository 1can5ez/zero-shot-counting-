# Zero-Shot Counting Pipeline

Bản lưu mã nguồn dự án nhóm về đếm đối tượng không cần huấn luyện theo lớp đích,
gồm notebook thực nghiệm, module Grounding DINO, xử lý đỉnh trên bản đồ mật độ và mã mô hình T2ICount.

## Nội dung

| Thành phần | Mô tả |
|---|---|
| `T2Icount (3).ipynb` | Notebook thực nghiệm; giữ các output đã lưu từ bản mã nguồn của nhóm |
| `module DINO.py` | Module phát hiện đối tượng sử dụng Grounding DINO |
| `module peak detection.py` | Xử lý hình thái học và phát hiện cực đại trên bản đồ mật độ |
| `T2ICount/` | Mã và tài liệu mô hình T2ICount được dự án tham khảo |
| `ImageClasses_FSC147.txt`, `Train_Test_Val_FSC_147.json` | Thông tin lớp và cách chia tập FSC-147 |

## Môi trường và dữ liệu

Notebook và các module có thành phần phụ thuộc Google Colab, gồm đường dẫn `/content/`, lệnh notebook
và tiện ích hiển thị của Colab. Cần kiểm tra các ô chuẩn bị môi trường, đường dẫn dữ liệu và trọng số trước khi chạy lại.
Việc đưa mã lên repository không đồng nghĩa quá trình huấn luyện hoặc đánh giá đã được chạy lại trên máy local.

Hướng dẫn cài đặt, dữ liệu FSC-147/CARPK và trọng số được giữ tại [T2ICount/README.md](T2ICount/README.md).
File `annotation_FSC147_384.json` khoảng 45 MB vẫn được giữ trên máy và được Git bỏ qua;
nguồn tải annotation được nêu trong tài liệu T2ICount. Dữ liệu ảnh và trọng số cũng không được đóng gói trong Git.

## Nguồn tham khảo

Dự án sử dụng mã T2ICount từ [cha15yq/T2ICount](https://github.com/cha15yq/T2ICount).
README và trích dẫn của công trình gốc được giữ nguyên trong thư mục `T2ICount/`.
Các bảng kết quả trong README của T2ICount thuộc tài liệu công trình gốc, không được xem là kết quả mới của repository này.
