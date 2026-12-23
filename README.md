# `bedivere` — Protocol Adapter Service (SOAP & gRPC ↔ REST)

## Penamaan
- **Asal Nama:** Sir Bedivere, ksatria yang dipercaya mengembalikan Excalibur ke *Lady of the Lake*.
- **Alasan Pemilihan:** Melambangkan tugas *hand-off* dan penjembatan yang reliabel antar sistem dan protokol berbeda.

## Informasi Layanan
- **Peran:** Protocol Adapter / Anti-Corruption Layer Service
- **Port Default:** `8005` (HTTP/SOAP) & `9005` (gRPC, opsional)
- **Milestone:** `M4`

## Tugas Utama
- Mentransformasikan request **SOAP/XML** atau **gRPC** masuk (*inbound*) menjadi panggilan **REST/JSON** ke service internal (`lancelot`, `merlin`, dll.).
- Mentransformasikan panggilan **REST/JSON** keluar (*outbound*) menjadi **SOAP/XML** atau **gRPC** untuk sistem eksternal (`POST /soap/outbound/{operation}`).
- Menangani parsing SOAP Envelope, mapping schema/protobuf, serta translasi error (`SOAP Fault` / `gRPC status` ↔ JSON error).
- Menyediakan `POST /soap`, `GET /soap/wsdl` (opsional), endpoint gRPC, dan `GET /health`.
