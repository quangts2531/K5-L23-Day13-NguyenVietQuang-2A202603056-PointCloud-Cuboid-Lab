# Báo cáo Day 13 — Nguyễn Việt Quang, 2A202603056

## 1. Kết luận trước
Mã số **2A202603056**, task **D13-2A202603056**; 10 frame: `s01f12`, `s01f51`, `s02f11`, `s02f32`, `s03f05`, `s03f57`, `s04f23`, `s04f54`, `s05f12`, `s05f33`. Tôi dùng Linux; tài khoản CVAT là `tool_admin`; phiên bản server CVAT là **2.74.1** (SDK Python là **2.83.0**). Trình duyệt mở CVAT là Chrome; MSSV của bạn ngồi cạnh là **2A202603024**.

Bảng A hiện có **67 cuboid**. Ít nhất là `s02f32`, `s03f57` và `s05f33`, mỗi frame có **5 cuboid**; theo số hộp đã gán, các frame này có ít đối tượng được đưa vào nhãn hơn. Phiếu tự kiểm còn **2/67 cảnh báo**, đều báo điểm LiDAR sát ngoài mép hộp. Tôi tin nhất số lượng và thống kê theo frame vì được xuất tự động; phần cần cẩn thận nhất là xác định điểm sát mép thuộc vật đang vẽ hay vật bên cạnh.

Trong CVAT, tôi đổi sang góc nhìn Top rồi xoay hoặc dịch góc nhìn để kiểm tra vật. Tôi vẽ bằng Shape và chỉnh hộp bằng cách nháy đúp, sau đó căn lại ở Top, Side và Front. Tôi bật `Cuboid orientation` để kiểm tra hướng, rồi dùng `preview` để đối chiếu hộp với ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ là `s01f12` và `s01f51`. Ảnh cần chụp: `t1-s01f12-3d.png`, `t1-s01f12-top.png`, `t1-s01f51-3d.png`, `t1-s01f51-top.png` (hai ảnh top cần đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f12` | Phía trước ở cạnh trên; +x sang trái, +y xuống (ra sau) | Khá phẳng; mặt đường khoảng 1,7 m dưới LiDAR | Xe con được gán xa nhất khoảng 37,0 m | Car, Bus, Pedestrian | Có Pedestrian phía trước bên phải; phía sau có nhiều Car | Có các cụm điểm thưa ở xa/ngoài lề, chưa đủ hình dạng để phân loại chắc chắn |
| `s01f51` | Phía trước ở cạnh trên; +x sang trái, +y xuống (ra sau) | Khá phẳng; mặt đường khoảng 1,7 m dưới LiDAR | Xe con được gán xa nhất khoảng 16,5 m | Car, Cyclist, Pedestrian | Bên phải có Cyclist và Pedestrian; phía sau có Car | Có các điểm rời thưa ngoài rìa, chưa đủ hình dạng để xác định class |

Ở hai frame này, camera cho biết màu và chi tiết thân xe, tư thế người (đi bộ hay đang đi xe), và chi tiết biển báo/vạch đường. LiDAR cho biết khoảng cách theo mét, hình dạng và vị trí 3D của vật, cùng phân bố điểm quanh xe kể cả hướng camera có góc mù.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f11` | Cạnh trên (−y); +x sang trái, +y xuống, cùng hướng nhìn Top như hai frame đã đọc kỹ | Cảnh có Bus, Cyclist và Pedestrian; các xe có hướng cùng chiều và ngược chiều. |
| `s02f32` | Cạnh trên (−y); +x sang trái, +y xuống | Chỉ có 5 Car được gán; hai xe xa ở khoảng 24,8–29,0 m lần lượt có 212 và 146 điểm trong hộp. |
| `s03f05` | Cạnh trên (−y); +x sang trái, +y xuống | Xe tập trung gần xe thu dữ liệu; idx 6 có cảnh báo 302 điểm sát ngoài mép hộp. |
| `s03f57` | Cạnh trên (−y); +x sang trái, +y xuống | Cyclist ở khoảng 19,8 m chỉ có 80 điểm trong hộp, thưa hơn các xe gần. |
| `s04f23` | Cạnh trên (−y); +x sang trái, +y xuống | Một xe có yaw 145,2°, nằm chéo so với các xe có hướng gần 90° hoặc 270°. |
| `s04f54` | Cạnh trên (−y); +x sang trái, +y xuống | Pedestrian ở khoảng 18,3 m có 82 điểm trong hộp nên hình dạng LiDAR thưa. |
| `s05f12` | Cạnh trên (−y); +x sang trái, +y xuống | Có hai Truck được gán; hai cột giao thông là vật ngoài năm class nên không gán cuboid. |
| `s05f33` | Cạnh trên (−y); +x sang trái, +y xuống | Hàng rào/cây che một phần cụm điểm phía sau; xe tải có nhiều điểm, còn vùng bị che thưa hơn. |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f51`, idx 2 | Car | Có, 270,4°; cùng chiều | Có | Có, đối chiếu cả ba hình chiếu và ảnh | Có; 4,829 × 1,852 × 1,422 m, trong dải sedan/hatchback |
| (b) xe buýt hoặc xe tải | `s02f11`, idx 9 | Bus | Có, 86,4°; ngược chiều | Có | Có, đối chiếu cả ba hình chiếu và ảnh | Gần khớp: dài 10,282 m và cao 3,195 m trong dải; rộng 2,824 m, cao hơn mốc 2,60 m |
| (c) người đi bộ hoặc xe hai bánh | `s01f51`, idx 7 | Cyclist (xe đạp có người) | Có, 269,3°; cùng chiều | Có | Có, đối chiếu cả ba hình chiếu và ảnh | Có; 1,670 × 0,660 × 1,745 m, trong dải xe đạp có người |

Vòng hiệu chuẩn: các điểm cần đối chiếu giữa người gán là tâm, kích thước và yaw. Tôi áp dụng guideline bằng cách căn hướng theo đầu xe/chiều đi đã đối chiếu với ảnh, bao các điểm của đúng vật trong point cloud, và đặt đáy theo mặt đường; vật quá thưa hoặc không đủ cơ sở nhận dạng thì không đoán class. Không ghi nhận vật nào phải bỏ qua vì thiếu cơ sở trong các frame đã rà soát.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s05f33`; `t4-1-bong-che.png`; task cá nhân `D13-2A202603056` | Giả thuyết: hàng rào và cây che một phần đường truyền LiDAR; một số tia bị hàng rào chắn hoặc phản xạ tại đó. | Cụm điểm phía sau hàng rào/cây thưa và bị che một phần. | Gán vật khi còn đủ cơ sở nhận dạng; bật `occluded` nếu bị che, nhưng cuboid vẫn bao phần vật suy luận được. |
| 2. Thưa ở xa | `s02f32`; `t4-2-thua-o-xa.png`; task cá nhân `D13-2A202603056` | Giả thuyết: khoảng cách xa làm mật độ điểm trên vật giảm. | Các vật xa chỉ có ít điểm rời, hình dạng kém rõ hơn vật gần. | Chỉ gán khi nhận ra vật và có đủ cơ sở về hình dạng; nếu quá thưa thì không đoán, ghi `LOW_VISIBILITY` hoặc `UNCERTAIN_SCOPE`. |
| 3. Phản xạ thấp / ít điểm bất thường | `s04f54`; `t4-3-phan-xa-thap.png`; task cá nhân `D13-2A202603056` | Giả thuyết: bề mặt tối/ít phản xạ hoặc góc chiếu xiên khiến LiDAR nhận lại ít tia. | Một số vùng/vật có ít điểm phản hồi so với các bề mặt xung quanh. | Dùng hình dạng điểm và ảnh để quyết định; không nới hộp theo suy đoán. Nếu không đủ căn cứ nhận dạng thì bỏ qua và ghi `LOW_VISIBILITY`. |
| 4. Điểm lạ | `s05f12`; `t4-4-diem-la.png`; task cá nhân `D13-2A202603056` | Giả thuyết: hai cột giao thông là vật thể mảnh, tạo cụm phản hồi nhỏ và dễ bị nhầm với điểm lạ. | Hai cụm điểm đứng thẳng, tương ứng với hai cột giao thông trong ảnh; không có hình dạng xe hoặc người. | Không gán nhãn vì cột giao thông không thuộc năm class; không biến điểm rời/vật ngoài class thành cuboid. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| (`s01f51`, 2, Car) | −1,041 m | 1,422 m | −1,752 m | 6,43 m | 6,52 m | 270,4° | Chạm trong sai số; phiếu tự kiểm ghi gap mặt đường cục bộ 0,11 m |
| (`s02f11`, 9, Bus) | −0,378 m | 3,195 m | −1,976 m | 30,55 m | 30,55 m | 86,4° | Trong ngưỡng 0,3 m; gap mặt đường cục bộ 0,25 m, gần ngưỡng |
| (`s01f51`, 7, Cyclist) | −0,538 m | 1,745 m | −1,411 m | 10,14 m | 10,16 m | 269,3° | Chạm trong sai số; phiếu tự kiểm ghi gap mặt đường cục bộ 0,04 m |

Trong 67 cuboid, gần nhất là (`s03f05`, idx 1, Car): `dist_m` = 3,72 m, r = 3,86 m; xa nhất là (`s01f12`, idx 7, Car): `dist_m` = 37,04 m, r = 37,05 m. Xe đạp có người (`s01f51`, idx 7) có kích thước 1,670 × 0,660 × 1,745 m, nằm trong khoảng xe đạp ở bảng 4.3; xe con (`s01f51`, idx 2) là 4,829 × 1,852 × 1,422 m, nằm trong khoảng sedan/hatchback. Xe cùng chiều phía trước (`s01f51`, idx 6) có yaw 271,1°; xe ngược chiều (`s02f11`, idx 1) có yaw 90,1°, gần các hướng tham chiếu 270° và 90°.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| (`s03f05`, 1, Car) | 3,72 m | 2039 |
| (`s01f51`, 6, Car) | 16,48 m | 369 |
| (`s02f32`, 1, Car) | 24,83 m | 212 |
| (`s01f12`, 7, Car) | 37,04 m | 53 |

Trong mẫu này, xe con xa khoảng 10 lần (3,72 m lên 37,04 m) còn 53/2039 ≈ 2,6% số điểm. Xu hướng giảm theo khoảng cách khớp đường cong bài giảng: mẫu 0–10 m có 2039 điểm so với khoảng 1968; 20–30 m có 212 so với 214; các mẫu 10–20 m (369 so với 718) và 30–40 m (53 so với 72) thấp hơn, có thể do góc nhìn và mức che khuất khác nhau.

Phiếu tự kiểm còn hai cảnh báo sát mép hộp: `s01f12`, idx 2 (637 điểm) và `s03f05`, idx 6 (302 điểm). Tôi giữ nguyên vì chưa đủ căn cứ để kết luận các điểm sát mép thuộc vật đang gán hay vật bên cạnh, nên không nới hộp theo suy đoán. Bảng A và phiếu tự kiểm không lưu lịch sử trước/sau `preview`; vì vậy không xác định được hai cuboid đã sửa và nội dung sửa chỉ từ các file này.

Đối chiếu chéo: chưa có MSSV bạn cùng kiểm hoặc hai số đã đối chiếu trong các file nộp, nên chưa thể ghi kết quả mà không đoán.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
Với model, nhãn 3D đo bằng mét biểu diễn vị trí và kích thước thực của vật, không phụ thuộc độ phân giải hay góc nhìn của camera như pixel. Vật thưa điểm cần quy tắc riêng vì LiDAR chỉ ghi nhận một phần bề mặt; nếu suy đoán phần bị thiếu tùy tiện, nhãn sẽ không nhất quán.

- Công cụ: trợ lý AI Codex.
- Câu hỏi chính: hỗ trợ điền và rà báo cáo từ bảng A, phiếu tự kiểm, ảnh và ghi chú.
- Cách dùng: đối chiếu số liệu với các file, rồi dùng nội dung có căn cứ; không tự điền thông tin thao tác hoặc kiểm chéo không có trong dữ liệu.

Điều còn chưa chắc: hai cụm điểm sát mép ở `s01f12` idx 2 và `s03f05` idx 6 thuộc vật đang gán hay vật bên cạnh. Lỗi phát hiện sau hạn: chưa ghi nhận.
