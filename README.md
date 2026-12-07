# Lab 9 - Kubernetes & Microservices

- Sinh viên: Nông Văn Nguyên
- MSSV: DTC235180138
- Hướng dẫn: https://github.com/PhamThuongBlog/VHBTPM_DevOps_2026/blob/main/Labs/B%C3%A0i%209/Lab9_HuongDan.md

## Trạng thái

Đã chuẩn bị các manifest theo hướng dẫn và cài Minikube trên máy Windows.
Chưa hoàn thành triển khai cluster, kiểm tra self-healing, networking,
scale, rolling update và rollback. Chưa có ảnh minh chứng thực hành.
Đây là bản chuẩn bị, chưa phải bài nộp hoàn chỉnh.

## Các file

- `deployment-nginx.yaml`: Deployment Nginx với 3 replicas.
- `service-nginx.yaml`: Service ClusterIP.
- `service-nginx-np.yaml`: Service NodePort.
- `service-nginx-lb.yaml`: Service LoadBalancer.
- `student-api.yaml`: API Node.js và Service NodePort.
- `student-frontend.yaml`: frontend Nginx và Service NodePort.
- `ho_ten_mssv.txt`: thông tin sinh viên.

## Tiếp tục thực hành

1. Khởi động Docker Desktop và Minikube theo hướng dẫn.
2. Apply manifest Nginx và các Service; kiểm tra 3 replicas và self-healing.
3. Apply `student-api.yaml`, chạy `minikube service api-svc --url`.
4. Thay placeholder `<IP/Port thực tế mà trình duyệt truy cập được>`
   trong `student-frontend.yaml` bằng URL API vừa nhận, giữ tunnel chạy.
5. Apply frontend và mở bằng `minikube service frontend-svc`.
6. Thực hành scale, update, rollback, debug và lưu ảnh minh chứng.

Các image Node 18/20 trong bài là phiên bản dùng để minh họa theo giáo trình;
cần chọn phiên bản còn được hỗ trợ nếu sử dụng cho hệ thống thực tế.
