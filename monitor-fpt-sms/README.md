# SMS RabbitMQ – Alertmanager Silence

## Tạo Silence cho 8 queue trong 365 ngày

Chỉ chạy khi chưa có Silence tương ứng. Giữ nguyên cảnh báo `RabbitmqQueueTooManyUnack`.

```bash
amtool silence add \
  'alertname=~"RabbitmqQueue(NoConsumer|TooManyReady)"' \
  'job="SMS-RabbitMQ-Queues"' \
  'vhost="root_vhost"' \
  'queue=~"dlr_vg|onprem_retry_queue|call_service_vnm|login|notification_login|quota_cycle_queue|billing-status|dlr_ht"' \
  --duration=8760h \
  --author="thanhnv" \
  --comment="SMS RabbitMQ - Exclude 8 legacy queues from NoConsumer and TooManyReady notifications" \
  --alertmanager.url=http://10.1.90.46:9093
```

## Kiểm tra Silence và thời điểm hết hạn

```bash
amtool silence query --alertmanager.url=http://10.1.90.46:9093
```

<details>
<summary>Kết quả trên sms-zabbix ngày 21/12/2026 · Hết hạn 21/12/2027 lúc 16:54:52 (giờ Việt Nam)</summary>

```text
Warning: amtool version (0.23.0) and alertmanager version (0.27.0) are different.
ID          0ffc166c-d190-4106-8a67-08845da03d86
Matchers    alertname=~"RabbitmqQueue(NoConsumer|TooManyReady)" job="SMS-RabbitMQ-Queues" vhost="root_vhost" queue=~"dlr_vg|onprem_retry_queue|call_service_vnm|login|notification_login|quota_cycle_queue|billing-status|dlr_ht"
Ends At     2027-12-21 09:54:52 UTC
Created By  thanhnv
Comment     SMS RabbitMQ - Exclude 8 legacy queues from NoConsumer and TooManyReady notifications
```

</details>

## Kiểm tra các alert đang bị tắt thông báo

```bash
amtool alert query --silenced --alertmanager.url=http://10.1.90.46:9093
```

<details>
<summary>Kết quả trên sms-zabbix ngày 21/12/2026 · 12 alert suppressed (8 NoConsumer, 4 TooManyReady)</summary>

```text
Warning: amtool version (0.23.0) and alertmanager version (0.27.0) are different.
Alertname                  Starts At                Summary                                                         State
RabbitmqQueueTooManyReady  2026-12-21 09:03:03 UTC  RabbitMQ queue backlog (root_vhost/onprem_retry_queue)          suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/quota_cycle_queue)   suppressed
RabbitmqQueueTooManyReady  2026-12-21 09:03:03 UTC  RabbitMQ queue backlog (root_vhost/dlr_vg)                      suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/login)               suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/notification_login)  suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/dlr_ht)              suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/billing-status)      suppressed
RabbitmqQueueTooManyReady  2026-12-21 09:03:03 UTC  RabbitMQ queue backlog (root_vhost/billing-status)              suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/onprem_retry_queue)  suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/call_service_vnm)    suppressed
RabbitmqQueueNoConsumer    2026-12-21 09:03:03 UTC  RabbitMQ queue has no consumer (root_vhost/dlr_vg)              suppressed
RabbitmqQueueTooManyReady  2026-12-21 09:03:03 UTC  RabbitMQ queue backlog (root_vhost/call_service_vnm)            suppressed
```

</details>

Alert có thể vẫn hiện `FIRING` trên Prometheus trong khi Alertmanager hiển thị `suppressed`.
