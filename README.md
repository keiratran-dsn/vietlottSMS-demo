# Vietlott SMS · Home prototype

Prototype HTML/CSS/JS tĩnh của màn **SCR-01 Home Vietlott (phương án E)**, dựng từ Figma `[Vietlott] Vé số Vietlott`, node `10181:37812`.

Animation có trong bản này:
- Đầu trang: ảnh tĩnh, không animation; thanh tiêu đề chữ trắng, cuộn xuống chuyển nền trắng.
- Đếm ngược từng chữ số có hiệu ứng lật; dấu ":" nhấp nháy; jackpot hiện ngay giá trị và tăng dần.
- Carousel vé jackpot tự trượt, chấm vị trí co giãn, kéo tay thì dừng tự trượt.
- Bingo18 hết giờ thì quay số mới (bóng lăn rồi bật ra), tăng mã kỳ.
- Tag "Quay hôm nay" có vệt sáng, tag HOT lắc nhẹ, phản hồi khi chạm, các khối hiện dần khi cuộn.
- Hướng dẫn nổi (Thần Tài, Figma 10261:14878): sau 1 s bảng "Hướng dẫn chơi Vietlott" bật lên; mascot nấp sau bảng, ló mũ ra, dừng một nhịp rồi trồi lên hẳn và vẫy tay phải 4 lần; sau đó nhún nhẹ liên tục. Chỉ diễn 1 lần khi vào trang, sau đó mascot đứng yên trên bảng, nhún đung đưa nhẹ, không thụt vào; X để tắt.
- Tôn trọng "Giảm chuyển động" của hệ điều hành.

Chạy: mở `index.html`, không cần build.

## Trung tâm hướng dẫn (HD-01 · Figma 10320:14340)
- Mở khi bấm Thần Tài / bảng "Hướng dẫn chơi Vietlott" hoặc ô "Hướng dẫn chơi" ở Kênh tiện ích; trượt vào từ phải, nút quay lại (hoặc Esc) để đóng.
- Lịch quay thưởng: mặc định chọn thứ hôm nay, bấm T2…CN để đổi ngày. Dữ liệu: Bingo18 06:00–21:59 (6 phút/kỳ), Lotto 5/35 13:00 và 21:00 hằng ngày; 18:00 Power 6/55 + Max 3D Pro (T3, T5, T7), Mega 6/45 (T4, T6, CN), Max 3D/3D+ (T2, T4, T6).
- Bấm ô sản phẩm mở màn Hướng dẫn sản phẩm (HD-02 · Figma 10323:14217): tab logo 6 sản phẩm, giới thiệu, thời gian quay/giới hạn mua, Cách chơi, Cơ cấu giải thưởng, Lưu ý, nút Chơi ngay. Nội dung Power 6/55 theo Figma; 5 sản phẩm còn lại tổng hợp từ thông tin công khai của Vietlott, cần PO đối chiếu thể lệ (riêng Max 3D Pro chưa ghi điều kiện trúng từ giải Nhất trở xuống).
- Cẩm nang › "Hướng dẫn đăng ký tài khoản dự thưởng Vietlott SMS" mở màn Hướng dẫn đăng ký (HD-03 · Figma 10326:14309): thẻ Điều kiện đăng ký mở/thu gọn (nội dung từ HD-03b), thanh 4 bước bấm được; ảnh hướng dẫn của cả 4 bước nằm trên một dải cuộn ngang liền, vuốt hết bước này sang thẳng bước sau và thanh bước tự chuyển theo. Bước 1–2 theo Figma; bước 3–4 chưa có trong Figma nên dùng chữ tạm và ô "ảnh đang cập nhật".
- Hai mục Cẩm nang còn lại hiện thông báo (chưa có màn chi tiết).
- Câu hỏi thường gặp đã chuyển từ Home sang cuối màn này (accordion bấm để mở/đóng).

## Kênh tiện ích (Figma 10403:47400)
- 5 ô mở màn điều hướng tương ứng, trượt vào từ phải; Esc hoặc nút đóng/quay lại để về Home. Màn là ảnh tĩnh xuất từ Figma, phủ vùng bấm trong suốt.
- Tài khoản, Lịch sử mua, Kết quả xổ số: webview Vietlott SMS. Nút ✕ về Home; tab dưới Kết quả / Lịch sử / Cá nhân chuyển qua lại giữa 3 màn, Trang chủ về Home; "Mua vé ngay" về Home.
- Quản lý hạn mức: màn "Thông tin liên kết" của Viettel Money, mũi tên quay lại.
- CSKH: "Trung tâm hỗ trợ"; câu "Hướng dẫn đăng ký tài khoản dự thưởng…" mở màn HD-03; các câu khác và "Trò chuyện ngay" hiện thông báo.
- Hướng dẫn chơi: mở Trung tâm hướng dẫn (HD-01) như trước.
