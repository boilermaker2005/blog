# 理解领域语义

设计一个消息发送系统。该系统支持短信、邮件、App Push、微信，未来可能支持更多渠道。这些渠道发送接口的输入并不完全一样。

如：
- 短信可能是：手机号、模板 ID、模板参数、签名。
- push 可能是：deviceToken、title、body。
- 邮件可能是：from、to、cc、bcc、subject、htmlBody、attachments。

思考领域语义不应该仅从 ‘提取公共字段’ 的角度考虑，而是思考它们真正共享的 ‘业务语义’。这些渠道的字段在形式上相似，不代表这就是其共享的业务。

对于该案例，业务语义其实就是：特定渠道的发送方，通过自己能处理的输入，发送一条消息。

``` java
interface MessageRequest { 
	// 类型族标记，如果业务不需要统一识别这一族类型，则无需抽象该接口
}

final class MailRequest implements MessageRequest {
    String from;
    List<String> to;
    String subject;
    String body;
    List<Attachment> attachments;
}

final class SmsRequest implements MessageRequest {
    String phoneNumber;
    String templateId;
    Map<String, Object> templateParams;
}
```

``` java
interface MessageSender<R extends MessageRequest> {
    SendResult send(R request);
}

class MailMessageSender implements MessageSender<MailRequest> {
    @Override
    public SendResult send(MailRequest request) {
        ...
    }
}
```

# 能力建模

设计一个文件存储系统。存储方式包括本地磁盘、阿里云 OSS、AWS S3 等。这些方式具有不同的能力。

本质上，这是一个二维矩阵：

| Storage | CRUD | Presigned URL | Multipart | Versioning |
| ------- | ---- | ------------- | --------- | ---------- |
| Local   | ✓    | ×             | ×         | ×          |
| Ali OSS | ✓    | ✓             | ✓         | 可能         |
| S3      | ✓    | ✓             | ✓         | ✓          |
自然就有两种建模方式：

1. 类继承建模：FileStorage -> AliOssFileStorage、S3FileStorage、LocalFileStorage
2. 能力建模：Presigned URL Capability、Multipart Capability、Versioning Capability

这分别对应了矩阵的横向和纵向。

抽象方式：

``` java
interface FileStorage {
    void upload(...);
    void download(...);
    void delete(...);
}

interface PresignedUrlCapability {
    String generatePresignedUrl(...);
}

interface MultipartUploadCapability {
    void multipartUpload(...);
}
```

``` java
class AliOssFileStorage
        implements FileStorage,
                   PresignedUrlCapability,
                   MultipartUploadCapability {
}

class S3FileStorage
        implements FileStorage,
                   PresignedUrlCapability,
                   MultipartUploadCapability,
                   VersioningCapability {
}

class LocalFileStorage implements FileStorage {
}
```

而调用方到底应该依赖谁，这要看调用方真正关心什么，也就是真正的业务需求。如果业务需求已经规定，调用阿里云 OSS 的特有签名接口，那么我们不应抽象掉 AliOssFileStorage，强行让其依赖能力接口，因为业务语义已经做出了要求。

没有任何原则说调用方永远不能依赖具体类。