# Báo cáo Day 16 · Triển khai chatbot trên cloud

> **Trạng thái:** lượt chạy cloud **chưa hoàn tất**. Image đã được đẩy lên Amazon ECR, nhưng ECS không khởi chạy được task vì tài khoản AWS bị chặn. Vì vậy báo cáo **không có** kết quả `/chat` và log từ cloud, và **chưa dọn được** tài nguyên AWS. Phần chạy trên máy cá nhân được ghi riêng và không thay cho bằng chứng cloud.

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Vũ Văn Hảo · 2A202603419 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`, CloudFormation, ECS Fargate), chạy trong WSL Ubuntu |
| Tên lab và Region | `day16-2a202603419` · `ap-southeast-2` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:fb43cf0951a0d76df021575e6a2984094da6b2a5c39da7d75fb46871b1e2dac6` |

## Deploy và kiểm chứng API

### Đã đạt trên cloud (30/11/2026, giờ UTC+7)

Tạo secret trong Secrets Manager, tạo stack nền bằng CloudFormation, build và push image lên ECR.

Dòng push image, lấy từ lịch sử build của Docker (đã che mã tài khoản):

```text
pushing manifest for <account>.dkr.ecr.ap-southeast-2.amazonaws.com/day16-2a202603419:v1@sha256:fb43cf0951a0d76df021575e6a2984094da6b2a5c39da7d75fb46871b1e2dac6 0.7s done
```

Ở bước cập nhật stack, task definition được tạo xong (`Task CREATE_COMPLETE`) và ECS service bắt đầu được tạo (`Service CREATE_IN_PROGRESS`).

### Bị chặn

Sự kiện của ECS service `chatbot`:

```text
2026-11-30T17:28:41+07:00 (service chatbot) was unable to place a task because your account is currently blocked.
```

Số task đang chạy: 0. Stack còn ở `UPDATE_IN_PROGRESS` khi kiểm tra lúc 17:35. Không có dòng `Deployed v1` và **không có `DAY16_SMOKE` từ cloud**.

### Kiểm chứng bổ sung trên máy cá nhân (không phải cloud)

Ngày 02/12/2026, build image từ thư mục `app/` và chạy bằng Docker trên máy cá nhân với `APP_VERSION=v1`. Đây là image build riêng trên máy, không phải container chạy từ ECR. Container được chỉ định DNS riêng (`--dns`) vì cấu hình DNS của Docker không còn đúng sau khi đổi mạng. Địa chỉ gọi là `127.0.0.1:18765`.

`/ready` trả `{"status":"ok"}`. Kết quả `app/smoke.py` (lần thử thứ 3, lúc khoảng 00:10):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "af073241b98044f4aa4cd3d3eff3f032", "reply": "Dựa trên ghi chú Day 16 (AWS), quy trình triển khai chatbot gồm các bước chính sau:\n\n1.  **Lưu trữ (ECR):** Đẩy container image của chatbot lên Amazon Elastic Container Registry (ECR).\n2.  **Lập lịch (ECS):** Cấu hình Amazon ECS để quản lý và chạy các tác vụ (tasks) dựa trên image đó.\n3.  **Tính toán (Fargate):** Sử dụng AWS Fargate để cung cấp hạ tầng tính toán (serverless) cho chatbot.\n4.  **Giám sát (CloudWatch):** Theo dõi log và trạng thái hoạt động của chatbot thông qua Amazon CloudWatch."}
```

Hai lần thử trước đó trong cùng lượt chạy trả 502 (`error_type=GoogleAPIError`). Gọi trực tiếp Gemini API ít phút trước đó nhận HTTP 503 `UNAVAILABLE` (model đang quá tải).

## Đối chiếu log

**Không có log `chat_ok` từ CloudWatch** vì chưa có task nào chạy.

Log của container **trên máy cá nhân**:

```text
INFO:     agent_ready version=v1 provider=gemini model=gemini-3.1-flash-lite
WARNING:  chat_failed request_id=18337824edeb44d4bebd86e1e383f97b error_type=GoogleAPIError
WARNING:  chat_failed request_id=3421c5c80e8d4c6c8d1d32f85c2bc872 error_type=GoogleAPIError
INFO:     chat_ok request_id=af073241b98044f4aa4cd3d3eff3f032 version=v1 latency_ms=18976 tool_calls=1
```

Dòng `chat_ok` khớp `request_id` của kết quả smoke ở trên, release `v1`, `tool_calls=1`.

## Danh tính, đường request và secret

Phần này mô tả theo cấu hình trong `aws/infra.yaml` và `aws/lab.sh`. Luồng khi chạy chưa được kiểm chứng trên cloud vì không có task.

- **Danh tính deploy:** IAM user `day16-cli`, dùng qua AWS CLI trên máy cá nhân. Danh tính này tạo secret, tạo và cập nhật stack, push image. Trong lượt này user được gắn `AdministratorAccess`, rộng hơn mức cần cho lab.
- **Danh tính runtime:** IAM role `TaskExecutionRole`, do dịch vụ `ecs-tasks.amazonaws.com` assume. Role chỉ được kéo image từ đúng repository ECR, ghi log vào đúng log group và đọc đúng secret của lab (`secretsmanager:GetSecretValue` trên ARN đó). Task definition không khai báo task role, nên code ứng dụng không được cấp quyền AWS riêng.
- **Đường request:** máy của học viên → Internet → Internet Gateway của VPC → IPv4 công cộng của task Fargate, cổng 8080 → container. Security group chỉ cho phép IPv4 `/32` của học viên vào cổng 8080. Không có load balancer, kết nối là HTTP. Chiều ra chỉ mở cổng 443.
- **Secret:** học viên tự tạo `day16/day16-2a202603419/llm-api-key/gemini` trong Secrets Manager bằng `./aws/lab.sh create-secret`; giá trị lấy từ `.env`. Stack chỉ nhận ARN của secret. Khi khởi chạy task, ECS dùng `TaskExecutionRole` đọc secret và đưa vào biến môi trường `LLM_API_KEY` của container. Key không nằm trong image hay template.

## Dọn tài nguyên

**Chưa hoàn tất.** Không có dòng `cleanup_ok` và không có kết quả xóa secret.

- Chưa chạy `./aws/lab.sh destroy` và chưa chạy `aws secretsmanager delete-secret`.
- Ngày 02/12/2026, lệnh AWS CLI trả `InvalidClientTokenId` (`The security token included in the request is invalid`). Cùng thời điểm, tài khoản đã nhận thông báo bị đình chỉ.
- Stack `day16-2a202603419`, image trong ECR và secret có thể vẫn còn.

Lệnh sẽ chạy khi truy cập được khôi phục:

```bash
export AWS_REGION=ap-southeast-2 LAB_NAME=day16-2a202603419
aws cloudformation cancel-update-stack --stack-name "$LAB_NAME"   # nếu stack còn UPDATE_IN_PROGRESS
./aws/lab.sh destroy
aws secretsmanager delete-secret --secret-id "day16/$LAB_NAME/llm-api-key/gemini"
```

Sau lượt này cũng cần thay access key đã dùng, vì key từng hiển thị trong log terminal.

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần tự chọn `v1 → v2 → v1`.

### Bước bị chặn

| Nền tảng | Bước | Thông báo | Phần đã làm được |
| --- | --- | --- | --- |
| AWS | ECS khởi chạy task (30/11) | `unable to place a task because your account is currently blocked` | Secret, stack nền, image trên ECR, task definition |
| AWS | Xác minh tài khoản | Email *AWS Projects On Hold* yêu cầu giấy tờ, hạn 01/12. Đã tải lên 3 tệp lúc khoảng 14:11 ngày 01/12. Sau đó nhận email *AWS Projects Suspended* ghi chưa nhận được giấy tờ, hạn mới 06/12 | Chờ AWS xử lý |
| Google Cloud | Kích hoạt billing | Yêu cầu thanh toán một lần ít nhất ₫800.000; `billingEnabled: false` | Tạo project, cài và đăng nhập `gcloud` |
| Azure for Students (ngoài phạm vi lab) | Xác minh sinh viên | `Unable to confirm your University ID` | Không đăng ký được |

### Lỗi đã xử lý

| Lỗi | Cách xử lý |
| --- | --- |
| `env: 'bash\r': No such file or directory` | Đổi các tệp `.sh` sang kết thúc dòng LF |
| `LAB_NAME` không hợp lệ | Dùng chữ thường: `day16-2a202603419` |
| Bị từ chối thao tác ở `us-east-1` | Chuyển sang `ap-southeast-2` |
| `docker buildx build` lỗi phân giải DNS | Đổi DNS của Docker sang DNS của mạng đang dùng |
