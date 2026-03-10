# Session-1-B-i-3
[Bài tập] Hệ thống Quản lý Đặt phòng Khách sạn
Bài 1:
- Thực thể: Khách sạn (KhachSan), Phòng(Phong), Khách hàng (KhachHang), Đặt phòng (DatPhong), Thanh toán (ThanhToan), Đánh giá (DanhGia).
- Thuộc tính chính: tên, địa chỉ (KhachSan); loại phòng, giá (Phong); họ tên, email, số điện thoại (KhachHang); ngày đặt, ngày nhận, ngày trả, tổng tiền (DatPhong); phuong thức, số tiền (ThanhToan); điểm só, bình luận (DanhGia).
- Khóa chính: mã khách sạn (KhachSan), mã phòng (Phong), mã khách hàng (KhachHang), mã đặt phòng (DatPhong), mã thanh toán (ThanhToan), mã đánh giá (DanhGia).
- Khóa ngoại: mã khách hàng (KhachSan); mã khách sạn, mã khách hàng, mã đặt hàng (Phong); mã phòng (KhachHang); mã khách hàng, mã phòng (DatPhong); mã khách hàng, mã khách sạn (DanhGia).
Bài 2:
- Phân tích và thể hiện:
  + [KhachSan] (1) ---<có>--- (N) [Phong]: 1 khách sạn có nhiều phòng trong đó nhưng 1 phòng chỉ thuộc về 1 khách sạn duy nhất.
  + [KhachHang] (1) ---<đặt>--- (N) [DatPhong]: 1 khách hàng có thể đặt nhiều phòng và 1 booking chỉ thuộc về 1 khách hàng đặt.
  + [DatPhong] (N) ---<có>--- (N) [Phong]: 1 Booking có thể gồm nhiều phòng và 1 phòng có thể được Booking nhiều lần.
  + [DatPhong] (1) ---<có>--- (1) [ThanhToan]: 1 booking chỉ có thể thanh toán 1 lần, 1 thanh toán chỉ thuộc 1 booking.
  + [KhachHang] (1) ---<viết>--- (N) [DanhGia]: 1 kách hàng có thể viết nhiều đánh giá cho khách sạn nhưng 1 đánh giá chỉ được viết bởi duy nhất 1 khách hàng.
Bài 3:
- Thực thể trung gian:
  + [DatPhong] (N) ---<có>--- (N) [Phong]: Chi tiết đặt phòng
