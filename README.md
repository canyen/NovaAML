[README.md](https://github.com/user-attachments/files/35794129/README.md)
# NovaAML

NovaAML hỗ trợ chuyên viên phòng, chống rửa tiền (AML) phân tích mạng lưới giao dịch và ưu tiên điều tra theo tài khoản. Giải pháp bổ sung cho hệ thống giám sát giao dịch (TMS) của ngân hàng, công ty fintech và tổ chức trung gian thanh toán.

[Xem bản demo](https://novaaml-srdje7n8zuvnktzu7hnzhn.streamlit.app/) · [Notebook phân tích](notebooks/01_aml_graph_analysis.ipynb)

## Bài toán và giải pháp

Một giao dịch riêng lẻ có thể ít dấu hiệu bất thường. Khi xem cả mạng lưới, chuyên viên có thể nhận ra tiền được gom, rải hoặc chuyển vòng qua nhiều tài khoản. NovaAML biểu diễn tài khoản thành nút và giao dịch thành cạnh có hướng, rồi tổng hợp dấu hiệu theo tài khoản và cửa sổ thời gian.

Bản demo Streamlit chấm điểm từ 0 đến 100 dựa trên sáu dấu hiệu gồm rải tiền, gom tiền, chuyển vòng, chuyển tiếp nhanh, chia nhỏ giao dịch và đổi tiền tệ hoặc sử dụng Bitcoin. Điểm ưu tiên cộng thêm 25 điểm nếu tài khoản trùng danh sách SIMO mô phỏng, hoặc 10 điểm nếu cách tài khoản trong danh sách tối đa hai bước. Điểm ưu tiên tối đa là 100 và dùng để xếp thứ tự rà soát. Chuyên viên chịu trách nhiệm về kết luận điều tra.

| Chức năng | Kết quả |
| --- | --- |
| Hàng đợi cảnh báo | Sắp xếp tài khoản theo điểm ưu tiên và lọc theo dấu hiệu hoặc trạng thái xử lý. |
| Hồ sơ tài khoản | Xem đồ thị dòng tiền 1–2 bước, dòng thời gian và giao dịch liên quan. |
| Nhật ký quyết định | Ghi kết luận và lý do, tải dự thảo hồ sơ và xuất nhật ký CSV. |
| Kiểm chứng | Đối chiếu điểm mẫu hình với nhãn trên dữ liệu IBM AML. |

## Dữ liệu và kết quả kiểm chứng

Bản demo sử dụng [dữ liệu tổng hợp IBM AML](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml), phiên bản HI-Small gồm [5.078.345 giao dịch và 515.080 tài khoản](data/processed/meta.json). Một tài khoản được gắn nhãn dương nếu gửi hoặc nhận ít nhất một giao dịch có nhãn rửa tiền. Tỷ lệ nền ở cấp tài khoản là 1,23%.

| Chỉ số của điểm mẫu hình | Kết quả |
| --- | ---: |
| Average precision (hiển thị dưới tên PR-AUC) | 0,038 |
| ROC-AUC | 0,732 |
| Tỷ lệ tài khoản có nhãn dương trong 1.000 tài khoản đứng đầu | 13,5% |
| Tỷ lệ tài khoản có nhãn dương được phát hiện ở ngưỡng 50 | 1,8% |

Tỷ lệ nhãn dương trong nhóm 1.000 tài khoản đứng đầu cao gần 11 lần tỷ lệ nền. Ở ngưỡng 50, bộ quy tắc vẫn bỏ sót phần lớn tài khoản có nhãn dương. Hiệu quả giảm cảnh báo sai tại ngân hàng cần được kiểm chứng riêng. Kết nối TMS và SIMO đều được mô phỏng. Do danh sách SIMO được tạo một phần từ nhãn dữ liệu, bảng trên đánh giá điểm mẫu hình trước khi cộng điểm SIMO. Xem [mã tính chỉ số](app.py) và [notebook kiểm chứng](notebooks/01_aml_graph_analysis.ipynb).

## Định hướng sản phẩm

Theo hồ sơ dự thi, NovaAML dự kiến kết hợp **mạng nơ-ron đồ thị (GNN)** để học quan hệ giữa các tài khoản và **Isolation Forest** để phát hiện hành vi bất thường. Mục tiêu là xử lý gần thời gian thực trên hạ tầng do tổ chức tài chính quản lý, có mã hóa, phân quyền và nhật ký kiểm toán.

| Giai đoạn | Mục tiêu |
| --- | --- |
| Tháng 1–8 | Hoàn thiện sản phẩm mẫu và kiểm thử mô hình trên dữ liệu IBM AML. |
| Tháng 9–12 | Thử nghiệm tại ngân hàng ở chế độ chạy song song (Shadow Mode). |
| Từ tháng 13 | Chuẩn hóa bộ cài, thương mại hóa và mở rộng tích hợp. |

Mô hình doanh thu dự kiến gồm phí cấp phép phần mềm, phí triển khai và tích hợp, cùng phí bảo trì hằng năm.

## Chạy bản demo

Trên Windows, mở PowerShell trong thư mục dự án và chạy lệnh sau.

~~~powershell
powershell -ExecutionPolicy Bypass -File .\run_app.ps1
~~~

Để cài thủ công, tạo môi trường bằng `python -m venv .venv`, rồi kích hoạt bằng `.\.venv\Scripts\Activate.ps1` trên PowerShell hoặc `source .venv/bin/activate` trên macOS/Linux. Sau đó chạy các lệnh dưới đây.

~~~bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
~~~

Mở [http://localhost:8501](http://localhost:8501). Kho mã có [dữ liệu xử lý sẵn](data/processed/). Để tạo lại dữ liệu, chạy `python prepare_data.py` trước khi mở ứng dụng. Nhật ký trên bản demo trực tuyến dùng chung và có thể mất khi ứng dụng khởi động lại.

| Tệp | Vai trò |
| --- | --- |
| [app.py](app.py) | Giao diện Streamlit và quy trình rà soát. |
| [aml_core.py](aml_core.py) | Xử lý giao dịch, tính dấu hiệu và chấm điểm. |
| [prepare_data.py](prepare_data.py) | Tải dữ liệu Kaggle và chuẩn bị đầu vào. |
| [Notebook phân tích](notebooks/01_aml_graph_analysis.ipynb) | Phương pháp và kết quả kiểm chứng chi tiết. |
