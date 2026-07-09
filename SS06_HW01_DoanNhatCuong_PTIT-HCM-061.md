# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều
Hệ thống giỏ hàng (Shopping Cart) có đặc thù là dữ liệu thay đổi liên tục nhưng tính toàn vẹn (ACID) không đòi hỏi khắt khe như dữ liệu thanh toán. Việc lưu trữ trực tiếp vào SQL Database gây ra nút thắt cổ chai (bottleneck) về I/O trên đĩa từ. 
Việc sử dụng thiết kế Prompt đa chiều (Multiple Options & What-if) giúp AI không chỉ đưa ra một giải pháp thiển cận, mà còn phải đánh giá sự đánh đổi (Trade-offs) giữa các kiến trúc. Kịch bản What-if buộc AI phải tư duy đến khả năng chịu lỗi (Resilience/Fault tolerance) của hệ thống trong môi trường Production thực tế, qua đó đưa ra kiến trúc tối ưu nhất kèm giải pháp dự phòng (fallback).

## 2. Nội dung Prompt tối ưu

```text
Hãy đóng vai trò là một System Architect (Kiến trúc sư hệ thống) chuyên về các hệ thống thương mại điện tử chịu tải cao.

Bối cảnh: Giỏ hàng tạm thời (Shopping Cart) của khách hàng trên hệ thống SpeedyCart có tần suất đọc/ghi cực kỳ lớn. Hiện tại hệ thống ghi trực tiếp vào SQL Database khiến DB bị quá tải I/O và tăng độ trễ trang web. 

Nhiệm vụ của bạn:
1. Đề xuất ít nhất 3 phương án công nghệ khác nhau để lưu trữ dữ liệu giỏ hàng (Ví dụ: SQL Database, In-memory Redis Cache, Client-side Session/Cookie hoặc phương án nào tối ưu hơn).
2. Lập một bảng so sánh chi tiết các phương án trên dựa trên 4 tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, và Độ phức tạp triển khai.
3. Kịch bản giả định (What-if Scenario): Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách không biến mất hoàn toàn? (Hãy đề xuất cơ cấu hình Persistence RDB/AOF kết hợp fallback lưu tạm xuống SQL).
4. Cung cấp một đoạn mã Java Spring Boot cấu hình kết nối Redis (RedisTemplate) an toàn để triển khai phương án tối ưu nhất mà bạn đề xuất.
```

## 3. Minh chứng chạy thực tế (Kết quả từ AI)

**[AI Response]**

Dưới đây là thiết kế kiến trúc và giải pháp chi tiết cho hệ thống Shopping Cart của SpeedyCart:

### 1 & 2. Đề xuất phương án và Bảng so sánh (Trade-offs)

| Tiêu chí | Phương án 1: SQL Database | Phương án 2: Client-side (Cookie/Local Storage) | Phương án 3: In-memory Cache (Redis) |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | Rất chậm (Disk I/O) | Rất nhanh (Không gọi network/DB) | Cực nhanh (Đọc/ghi trên RAM, sub-millisecond) |
| **Đồng nhất dữ liệu**| Cao (ACID) | Thấp (Dữ liệu không đồng bộ giữa Web và App) | Cao (Tập trung trên Redis Cluster) |
| **Khả năng chịu lỗi** | An toàn, dữ liệu lưu cứng | Có thể bị xóa nếu user clear cache/cookie | Có rủi ro mất dữ liệu trên RAM nếu node crash |
| **Độ phức tạp** | Thấp (Có sẵn) | Rất thấp | Trung bình - Cao (Cần quản lý cluster) |

**Đề xuất:** Phương án 3 (Sử dụng Redis) là giải pháp tối ưu nhất cho bài toán hệ thống chịu tải cao, tần suất Read/Write liên tục.

### 3. Phân tích kịch bản giả định (What-if Scenario)
**Chuyện gì xảy ra nếu Redis crash/mất điện?**
Mặc định, Redis lưu dữ liệu hoàn toàn trên RAM. Nếu toàn bộ cụm Redis mất điện đột ngột, toàn bộ giỏ hàng của người dùng đang online sẽ bị xóa sạch, gây ảnh hưởng nghiêm trọng đến trải nghiệm người dùng và doanh thu.

**Giải pháp khắc phục và dự phòng:**
1. **Cấu hình Persistence trong Redis**:
   - Bật cơ chế **AOF (Append Only File)**: Cấu hình `appendfsync everysec` để lưu log các lệnh ghi xuống ổ cứng mỗi giây. Dữ liệu mất tối đa chỉ là 1 giây cuối cùng.
   - Bật cơ chế **RDB (Redis Database Backup)**: Chụp snapshot định kỳ (vd: mỗi 15 phút) để khôi phục nhanh.
2. **Cơ chế Fallback (Dự phòng) trong Ứng dụng**: 
   Khi ứng dụng (Spring Boot) bắt exception kết nối Redis thất bại (RedisConnectionFailureException), hệ thống sẽ chuyển sang chế độ suy thoái an toàn (Graceful Degradation). Toàn bộ thao tác thêm vào giỏ hàng tiếp theo sẽ được lưu tạm trực tiếp xuống SQL Database hoặc RabbitMQ để chờ xử lý, thay vì báo lỗi cho khách hàng.

### 4. Mã nguồn Java cấu hình RedisTemplate an toàn

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> shoppingCartRedisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        
        // Cấu hình Serializer cho Key là String
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        
        // Cấu hình Serializer cho Value là JSON thay vì Byte Array mặc định
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);
        
        template.afterPropertiesSet();
        return template;
    }
}
```
