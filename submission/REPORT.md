# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trần Anh Tú · 2A202603368 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`, CloudFormation) · ECS Fargate |
| Tên lab và Region | `day16-trananhtu` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:85d27e50a95f91d2e4f9456b79fd409476e31073345f12d6a2c64b592b7e5c60` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```
Deployed v1 (sha256:85d27e50a95f91d2e4f9456b79fd409476e31073345f12d6a2c64b592b7e5c60). Run aws/lab.sh endpoint to get the task URL.
```

Dịch vụ chạy trên ECS Fargate (`describe-services`): `status: ACTIVE`, `launchType: FARGATE`, `running: 1`, `desired: 1`. Task definition `day16-trananhtu:2` chạy image theo digest ở trên, `taskRoleArn: null`.

Kết quả `./aws/lab.sh verify`:

```
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "52dfaf244f0d485f8082ed2f122e4bfe", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính sau:\n\n- Với AWS: Sử dụng ECR để lưu trữ image, ECS để lập lịch dịch vụ, Fargate cung cấp compute, và CloudWatch nhận logs.\n- Với Google Cloud: Artifact Registry lưu trữ image, Cloud Run phục vụ container, và Cloud Logging nhận logs.\n- Về xử lý secrets: Cung cấp credential khi container khởi động, giữ giá trị của chúng ngoài image và logs ứng dụng để bảo mật."}
```

## Đối chiếu log

Dòng `chat_ok` trong CloudWatch log group `/ecs/day16-trananhtu` (`./aws/lab.sh logs`), khớp `request_id`:

```
2026-11-30T10:27:07.333000+00:00 ecs/chatbot/b2010d4149224510bdc22fc36b64649d INFO:     chat_ok request_id=52dfaf244f0d485f8082ed2f122e4bfe version=v1 latency_ms=3629 tool_calls=3
```

Release `v1`, `tool_calls=3`, `latency_ms=3629`. Dòng khởi động của task này: `agent_ready version=v1 provider=openrouter model=openai/gpt-4.1-mini`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-cli-TranAnhTu` (access key trên máy cá nhân, profile `day16-sandbox`). User này chạy `aws/lab.sh`, dùng CloudFormation, ECR (push image), ECS, Secrets Manager và CloudWatch Logs.
- **Danh tính runtime:** IAM role `TaskExecutionRole` do stack tạo. Role này kéo image từ ECR, ghi log vào CloudWatch và đọc đúng ARN secret. Container **không có task role** (`taskRoleArn: null`) vì mã chatbot chỉ gọi provider LLM qua HTTPS.
- **Đường request:** máy học viên → Internet → public IPv4 của task Fargate, cổng 8080 (security group chỉ cho IPv4 `/32` của học viên) → container FastAPI (`/healthz`, `/version`, `/chat`) → HTTPS tới OpenRouter. Log đi qua driver `awslogs` sang CloudWatch.
- **Secret:** key LLM nằm trong AWS Secrets Manager (`day16/day16-trananhtu/llm-api-key/openrouter`), tạo bằng `./aws/lab.sh create-secret` từ `.env` trên máy. ECS đọc secret theo ARN và inject vào biến `LLM_API_KEY` qua trường `Secrets` của task definition lúc khởi động. Key không nằm trong image, trong biến môi trường của task definition hay trong log.

## Dọn tài nguyên

Tên lab: `day16-trananhtu` (AWS, Region `ap-southeast-2`). Lệnh dọn đúng nhánh CLI, chạy từ cùng checkout, cùng profile và cùng Region:

```
./aws/lab.sh destroy
cleanup_ok lab=day16-trananhtu
```

Xóa hai secret đã tạo trong Secrets Manager (`aws secretsmanager delete-secret --region ap-southeast-2 --secret-id ...`), đầu ra có `DeletionDate`:

```
"Name": "day16/day16-trananhtu/llm-api-key/openai",     "DeletionDate": "2026-12-30T17:41:29.904000+07:00"
"Name": "day16/day16-trananhtu/llm-api-key/openrouter", "DeletionDate": "2026-12-30T17:41:32.612000+07:00"
```

Kiểm tra sau khi dọn: stack `day16-trananhtu` báo `does not exist`, ECR repository `day16-trananhtu` báo `RepositoryNotFoundException`, ECS cluster ở trạng thái `INACTIVE`. Secret `openai` là key bị OpenAI từ chối ở lượt verify đầu, `openrouter` là key dùng cho lượt chạy cuối.

## Phần tự chọn hoặc lỗi còn gặp

Không làm L4 (`v1 → v2 → v1`). Các sự cố đã gặp và cách xử lý:

1. **`us-east-1` bị chặn bởi SCP.** Lệnh đầu tiên báo `AccessDenied ... cloudformation:DescribeStacks ... with an explicit deny in a service control policy`. Kiểm tra bằng các lệnh chỉ đọc cho thấy ECR, ECS, EC2, SSM, CloudFormation bị chặn ở `us-east-1`, trong khi IAM và CloudWatch Logs cho phép. Cùng bộ lệnh chạy được ở `ap-southeast-2`, nên lab được chạy ở Region này.
2. **Lỗi 502 ở lượt verify đầu** với provider `openai`. Log container: `chat_failed request_id=ee56c4b0e77d4df0a86fc86c4d78794d error_type=OpenAIAuthenticationError`. Hạ tầng và `/healthz`, `/version` đều chạy; OpenAI từ chối key. Đã chuyển sang `openrouter`, tạo secret mới và deploy lại cùng image `v1` (cùng digest).
3. **Lỗi tương thích Windows/Git Bash** (không phải lỗi cloud): đường dẫn `/tmp` và `file:///e/...` không đọc được bởi `aws.exe`, `/ecs/...` bị đổi thành đường dẫn Windows, và `smoke.py` lỗi mã hóa cp1252 khi in tiếng Việt. Xử lý bằng thư mục tạm kiểu Windows, lớp bọc `aws` và `PYTHONIOENCODING=utf-8`; không sửa mã của lab.
