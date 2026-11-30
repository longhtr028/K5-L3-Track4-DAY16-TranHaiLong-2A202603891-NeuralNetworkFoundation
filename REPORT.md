# Báo cáo Day 16 · Nhận dạng biển báo

Mã học viên **2A202603891** · Seed **420076496** · Trợ lý AI thực hiện các dự đoán, lần chạy và phân tích theo yêu cầu của học viên.

## 0. Kết quả

**Val 92,30%**, macro-F1 **90,48%**. Nhật ký có 29 lần chạy, gồm lượt `final` tại `seed_offset=0`. Sai số dự đoán val trung bình là 2,46 điểm phần trăm.

## 1. Vì sao A học chậm?

A đạt 52,20% train và 45,37% val. Cả hai còn thấp, loss vẫn giảm và gradient ổn định. Cấu hình A còn underfit sau mười epoch. Cặp nhầm nhiều nhất là Speed limit 50 (lớp 2) thành Speed limit 30 (lớp 1), với 91 ảnh val. Loss bước 0 là 3,77, gần ln(43) = 3,76, nên thang loss ban đầu hợp lý. Với cùng 16 ảnh và 200 bước, loss sau chuẩn hoá giảm từ 1,5589 xuống 0,0145. Vòng lặp có thể học thuộc batch nhỏ, và độ lệch chuẩn HOG (0,047–0,205) khác các cột màu (0,186–0,275). B chỉ thêm chuẩn hoá theo thống kê train và nâng val từ 45,37% lên 88,06%.

## 2. Thí nghiệm

Các giá trị trong hàng gộp theo cùng thứ tự với mã lượt. LR là learning rate.

| Lượt | Mốc | Một thay đổi | Dự đoán → val | Quan sát |
| --- | --- | --- | --- | --- |
| A | Khởi điểm | SGD, đặc trưng gốc | 45,0% → 45,37% | underfit. Train và val cùng thấp, loss vẫn giảm. |
| B | A | Chuẩn hoá | 89,0% → 88,06% | ổn. Val tăng mạnh khi chỉ đổi thang đầu vào. |
| C | B | Momentum 0,9 | 90,1% → 90,49% | ổn. Val tăng thêm khi tích luỹ hướng cập nhật. |
| D-1e4 / D-1e3 / D-1e1 / D-03 / D-05 | C | LR 0,0001 / 0,001 / 0,1 / 0,3 / 0,5 | 53,0% / 83,0% / 87,0% / 55,0% / 5,4% → 52,35% / 88,11% / 82,25% / 58,29% / 20,41% | underfit / ổn / overfit / phân kỳ / phân kỳ. Bước quá nhỏ học chậm. Bước 0,3 và 0,5 làm loss mất hữu hạn. |
| E | C | AdamW | 80,0% → 87,65% | overfit. Giữ LR 0,01, val giảm. |
| E-lr | E | LR 0,001 | 91,0% → 90,80% | ổn. Hạ LR giúp AdamW lấy lại val. |
| F | C | Batch 1024 | 82,0% → 88,58% | ổn. Ít lần cập nhật hơn mỗi epoch. |
| F-lr / F-lr2 | F | LR 0,03 / 0,06 | 89,0% / 90,0% → 90,41% / 90,57% | ổn / ổn. Cả hai bước lớn hơn đều nâng val ở batch 1024. |
| G | C | 512 và 256 nơ-ron | 91,0% → 91,21% | ổn. Mạng rộng hơn tăng nhẹ val. |
| H | G | 40 epoch | 91,0% → 91,42% | ổn. Thêm epoch làm train gần hoàn hảo. Val loss thấp nhất là 0,308 ở epoch 7 và tăng lên 0,341 ở cuối lượt. |
| M | C | Sáu lớp ReLU | 81,0% → 83,28% | overfit. Train tốt hơn val rõ rệt. |
| M-sigmoid / M-tanh | M | Sigmoid / tanh | 5,4% / 83,0% → 4,65% / 87,55% | không học được / overfit. Sigmoid sâu có gradient lớp đầu rất nhỏ. |
| M-shallow | C | Sigmoid, một lớp ẩn | 85,0% → 90,21% | ổn. Mạng nông với sigmoid vẫn học được. |
| I | H | Dropout 0,4 | 92,4% → 92,04% | overfit. Val accuracy tăng, nhưng val loss tăng từ 0,266 lên 0,349 sau điểm tốt nhất. |
| J | I | Weight decay 0,0005 | 92,4% → 92,20% | ổn. Val tăng 0,16 điểm và val loss cuối giảm từ 0,349 xuống 0,289. |
| K | J | Cosine LR | 92,7% → 92,30% | ổn. Giảm bước học dần về cuối lượt. |
| L / X | K | Nhiễu 0,08 / làm mềm nhãn 0,03 | 92,7% / 92,5% → 92,09% / 92,14% | ổn / ổn. Cả hai thay đổi đều cho val thấp hơn K trên split này. |
| X-width | E-lr | 512 và 256 nơ-ron | 92,0% → 88,58% | overfit. Mạng rộng hơn làm val giảm 2,22 điểm dưới AdamW. |
| X-epochs | X-width | 28 epoch | 92,0% → 90,59% | overfit. Đường val loss cho thấy tác động của việc chạy lâu hơn. |
| X-dropout | X-epochs | Dropout 0,35 | 93,0% → 90,16% | overfit. Dropout làm val giảm 0,43 điểm ở cấu hình AdamW này. |
| X-cosine | X-dropout | Cosine LR | 93,4% → 92,14% | overfit. Thử giảm bước học cuối lượt. |
| final | K | Chạy lại cùng cấu hình | 92,3% → 92,30% | ổn. Giữ seed gốc để kiểm khả năng tái lập. |

Ba hình trong notebook. [Notebook](starter.ipynb)

1. **A, đường cong loss.** Train và val còn thấp và vẫn cải thiện. Chuẩn hoá đầu vào là thay đổi đầu tiên có hiệu quả.
2. **D-05, gradient theo bước.** LR 0,5 làm gradient lên khoảng 5.64e+18 và loss mất hữu hạn. Giảm về mức ổn định như ở C.
3. **M-sigmoid, gradient qua các lớp.** Tỉ số lớp đầu/lớp cuối chỉ 6.36e-05 và val 4,65%. Với cùng độ sâu, ReLU đạt 83,28%.

## 3. Cấu hình cuối

Chọn **K** theo val. MLP 512 → 256 dùng ReLU để học tổ hợp cạnh và màu từ 1.812 đặc trưng. Huấn luyện 40 epoch bằng SGD với momentum 0,9, learning rate ban đầu 0,01 và batch 128. Dropout 0,4 giảm phụ thuộc vào từng nơ-ron, weight decay 0,0005 phạt trọng số lớn, lịch cosine giảm bước học về cuối. Mean và std lấy từ train. `final` dùng lại cấu hình và seed gốc.

- Ba lượt cao nhất: K (92,30%), J (92,20%), X (92,14%).
- Ba lượt thấp nhất: M-sigmoid (4,65%), D-05 (20,41%), A (45,37%).
- Lớp có F1 thấp nhất là Roundabout mandatory (lớp 40). Trong 30 ảnh val của lớp này, 6 ảnh bị dự đoán thành End of no passing (>3.5 t) (lớp 42). Số mẫu và cặp nhầm gợi ý nên xem lại các ảnh của hai lớp để tìm nguyên nhân. Với biển STOP, precision 100% và recall 100% theo số đã làm tròn trong notebook.

## 4. Điều còn chưa chắc

Biểu đồ ba seed trong notebook cho thấy mức dao động của cùng cấu hình. Split theo từng biển vật lý giúp hạn chế trùng cảnh giữa train và val. Tuy vậy, val chỉ gồm một split và một số lớp có ít ảnh. Kết quả chỉ cho thấy hiệu quả trên split này. Tập test chỉ dùng để xuất dự đoán sau khi chốt mô hình.

## 5. Nếu có thêm 30 phút

Giữ cấu hình K, chỉ đổi dropout thành 0,2. Dự đoán val quanh 92,30%, dao động khoảng 0,5 điểm. So sánh val loss và macro-F1 để xem mức dropout đó có giúp các lớp hiếm hay không.
