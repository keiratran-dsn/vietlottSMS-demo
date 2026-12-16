# Vietlott SMS · Home prototype

Prototype HTML/CSS/JS tĩnh của màn **SCR-01 Home Vietlott (phương án E)**, dựng từ Figma `[Vietlott] Vé số Vietlott`, node `10181:37812`.

Animation có trong bản này:
- Đầu trang nền đỏ có minh hoạ bóng số, vé, quà: tia lấp lánh nhấp nháy, đồng xu loé sáng, quầng sáng quanh bóng 68; tiêu đề vào màn theo nhịp; thanh tiêu đề chữ trắng, cuộn xuống chuyển nền trắng.
- Đếm ngược từng chữ số có hiệu ứng lật; dấu ":" nhấp nháy; jackpot hiện ngay giá trị và tăng dần.
- Carousel vé jackpot tự trượt, chấm vị trí co giãn, kéo tay thì dừng tự trượt.
- Bingo18 hết giờ thì quay số mới (bóng lăn rồi bật ra), tăng mã kỳ.
- Tag "Quay hôm nay" có vệt sáng, tag HOT lắc nhẹ, phản hồi khi chạm, các khối hiện dần khi cuộn.
- Hướng dẫn nổi (Thần Tài, Figma 10261:14878): sau 1 s bảng "Hướng dẫn chơi Vietlott" bật lên; mascot nấp sau bảng, ló mũ ra, dừng một nhịp rồi trồi lên hẳn và vẫy tay phải 4 lần; sau đó nhún nhẹ liên tục. Sau 6,5 s hoặc khi cuộn quá 1 màn, mascot thụt xuống chỉ còn ló nửa đầu; 8 s sau tự trồi lên và vẫy lại, lặp liên tục (bấm bảng hoặc mascot để gọi ngay); X để tắt hẳn.
- Tôn trọng "Giảm chuyển động" của hệ điều hành.

Chạy: mở `index.html`, không cần build.
