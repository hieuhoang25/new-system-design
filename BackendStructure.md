1. Monolithic architecture(nguyên khối)
- Toàn bộ hệ thông năm trong 1 codebase
- Deploy đơn giản, dễ bắt đầu cho startup
- Debug dễ vì mọi thứ cùng 1 nơi
- Phù hợp team nhỏ, sản phẩm giai đoạn đầu
- Nhược điểm: khó sacle khi hệ thống lớn
- Thay đổi nhỏ -> phải deploy toàn hệ thống
- Dễ bị "Technical bebt" nếu không tách module rõ
2. Microservices architecture
- Chia hệ thống thành nhiều service nhỏ độc lập
- Mỗi service có DB riêng(Database per service)
- Scale từng service riêng biệt
- Dùng API hoặc message queue để giao tiếp
- Deploy độc lập -> tăng tốc phát triển
- Phưc tạp trong quản lý(network, monitoring)
- Phù hợp hệ thống lơn
3. Layered architecture (N-TIER)
![alt text](image-217.png)
- Chia thành các layer: controller -> service -> repository
- Tách biệt rõ business logic và data access
- Dễ maintain, dễ test
- Phù hợp hệ thông CRUD, Enterprise
- Có thể gây chậm nếu quá nhiều layer
- Dễ chuyển sang microservices say này.
4. Event-Driven Architecture
![alt text](image-218.png)
- Hệ thingis giao tiếp qua Event(Kafka, RabbitMQ)
- Producer -> publish event, consumer xử lý
- Tăng tính loose coupling
- Xử lý bất đồng bộ (async)
- Phù hợp hệ thống real-time, log, tracking
- Khó debug vì flow phân tán
- Cân đảm bảo event consistency
5. Serverless architecture
![alt text](image-219.png)
- Không quản lý server (aws lambda, cloud functions)
- Auto scale theo request
- Trả tiền theo usage
- Triên khai nhanh, phù hợp MVP
- Tích hợp tốt với cloud ecosystem
- Cold start có thể gây delay
- Khó kiểm soát khi hệ thống lớn
6. Hexagonal architecture(ports and adapters)
![alt text](image-220.png)
- Tách core business logic khỏi external systems
- giao tiếp qua ports(interface)
- adapter kêt nối DB, API, UI
- Dễ test (mock adapter)
- Dễ thay đổi ocnog nghệ mà không ảnh hưởng core
- Phù hợp hệ thống cần maintain lâu dài
- Học khó hơn so với layered
7. Clean architecture
![alt text](image-221.png)
- Tách hệ thông theo vòng tròn (domain-use case - interface)
- Business logic độc lập framework
- Dễ test, dễ maintain
- Áp dụng trong hệ thống lớn, phức tập
- Tránh phụ thuộc vào DB/UI
- Code ban đầu sẽ nhiều hơn
- Rất phì hợp senior level
