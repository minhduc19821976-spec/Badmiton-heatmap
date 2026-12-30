# Heatmap vùng hoạt động của vận động viên cầu lông
Theo dõi vận động viên gần camera: model FootNet (nhóm tự xây) tìm điểm
giữa hai chân, homography đổi sang tọa độ sân, rồi tạo heatmap.
# Thành viên
 1. Nguyễn Trần Gia Phú  - 25134078
 2. Nguyễn Minh Thiện    - 25134102
 3. Nguyễn Thị Bích Trâm - 25134102
 4. Nguyễn Đình Minh Đức - 25134019
# Thư viện sử dụng
- PyTorch: xây dựng và huấn luyện mô hình
- OpenCV: đọc, ghi video, xử lý ảnh, homography
- NumPy: tính toán mảng
- Matplotlib: vẽ đồ thị huấn luyện
- IPython: hiển thị ảnh xem trước trên Colab
- FFmpeg: chuyển định dạng video demo
# Nội dung
- footnet.ipynb: code huấn luyện và xử lý video
- footnet.pt: model đã train
- labels.csv: nhãn dữ liệu
- BaoCao.docx: báo cáo chi tiết

# Cách chạy
Mở 'footnet.ipynb' trên Google Colab (bật GPU), tải lên 'frames.zip',
'labels.csv' và video, rồi chạy lần lượt các ô.

Chi tiết phương pháp và kết quả xem trong BaoCao.docx.
