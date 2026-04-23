# Platform repo

System-wide documentation, không phụ thuộc bất kỳ service cụ thể nào.

- `docs/01-business/` — sản phẩm nghiệp vụ cần gì
- `docs/02-product/` — product team chia feature
- `docs/03-architecture/` — tech lead quyết high-level
- `docs/04-integration/` — contract giữa các service
- `docs/adr/` — quyết định kiến trúc system-wide (immutable)

**Canonical rule:** mọi doc ở repo này là chân lý cho toàn hệ thống. Service repo chỉ chứa doc của chính service đó.