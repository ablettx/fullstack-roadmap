# 4.10 文件上传与对象存储

> 目标：安全高效地上传下载文件，大文件走直传。

---

## 一、方案对比

| 方案 | 适用 | 优点 | 缺点 |
|------|------|------|------|
| 表单直传后端 | 小文件 (<10MB) | 简单 | 占后端带宽/CPU |
| 后端转发 OSS | 需加工 | 可处理 | 流量过后端 |
| **预签名直传** | 大文件 | 省带宽、快 | 前端复杂些 |
| 分片上传 | 超大文件 | 可断点续传 | 实现成本高 |

## 二、小文件：multipart/form-data

### NestJS
```ts
@Post('upload')
@UseInterceptors(FileInterceptor('file', {
  limits: { fileSize: 5 * 1024 * 1024 },
  fileFilter: (_req, file, cb) => {
    if (!['image/jpeg', 'image/png'].includes(file.mimetype))
      return cb(new BadRequestException('类型不允许'), false);
    cb(null, true);
  },
}))
upload(@UploadedFile() file: Express.Multer.File) {
  return this.service.save(file);
}
```

### 校验
- **大小**上限
- **类型**白名单（mimetype + 扩展名 + magic number）
- **文件名**重命名（UUID）、不要用用户输入做路径

## 三、对象存储直传（推荐）

### 流程
```
1. 前端请求后端：POST /upload/presign { filename, contentType }
2. 后端校验权限、生成 presigned PUT URL
3. 前端 PUT 直接传 OSS
4. 前端通知后端：POST /upload/complete { key }
5. 后端记录到 DB
```

### S3 预签名
```ts
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const key = `uploads/${userId}/${randomUUID()}.${ext}`;
const cmd = new PutObjectCommand({
  Bucket: 'my-bucket',
  Key: key,
  ContentType: mimetype,
});
const url = await getSignedUrl(s3, cmd, { expiresIn: 300 });
return { url, key };
```

### 安全
- URL 短 TTL（5 min）
- 限制 `ContentType`、`ContentLength`
- 桶默认**私有**（别用 public-read）
- 下载走后端签名 URL（校验权限后签）

## 四、分片上传

大文件（>100MB）：
```
initiate → uploadPart × N → complete
```

S3 / 阿里 OSS 都支持 Multipart Upload，前端用官方 SDK。

**优点**：
- 断点续传
- 并发分片，提速
- 失败只重传失败分片

## 五、下载

### 私有文件
- 不暴露 OSS URL
- 后端签发临时 URL（短 TTL）
- 或后端代理流式读取

### 大文件流式
```ts
@Get(':id/download')
async download(@Param('id') id: string, @Res() res: Response) {
  const stream = await s3.send(new GetObjectCommand({ Bucket, Key }));
  res.setHeader('Content-Disposition', `attachment; filename="${name}"`);
  (stream.Body as Readable).pipe(res);
}
```

**Range 请求**：支持断点续传 / 视频拖动。

## 六、图片处理

### 路径
- 直传原图 → 触发器（S3 Event / OSS 函数）生成缩略图
- 或用 **图床服务**（Imgix / 阿里 OSS 图片服务）URL 参数实时处理

```
https://cdn.example.com/avatar.jpg?x-oss-process=image/resize,w_200
```

## 七、安全加固

### 病毒扫描
- 上传后异步扫描（ClamAV、AWS GuardDuty）
- 未扫描前不可下载

### 防盗链
- Referer 校验
- 签名 URL

### 敏感内容检测
- 图片：内容审核 API
- 文档：关键词 / 规则

### 存储分区
```
s3://bucket/
  public/            公开读
  uploads/<uid>/     用户上传（私有）
  tmp/               临时（有 lifecycle 自动清理）
```

## 八、元数据

DB 表：
```sql
CREATE TABLE files (
  id        UUID PRIMARY KEY,
  user_id   UUID,
  key       TEXT,         -- OSS key
  filename  TEXT,         -- 原始文件名
  mimetype  TEXT,
  size      BIGINT,
  status    TEXT,         -- pending / active / deleted
  created_at TIMESTAMPTZ
);
```

## 九、生命周期

- 临时文件：`tmp/` 前缀 + lifecycle 规则 7 天清理
- 软删除：标记 `status=deleted`，后台定期清
- 归档：冷数据转 Glacier / IA 层

## 十、动手

1. 实现预签名直传（前端 + 后端）
2. 大文件分片上传 + 断点续传
3. 私有文件下载（后端签发临时 URL）
4. 加类型/大小校验 + 异步病毒扫描占位

---

← 返回 [阶段 4 README](./README.md)
