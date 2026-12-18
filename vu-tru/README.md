# Vũ trụ 3D

Trang web vũ trụ 3D vẽ bằng ký tự ASCII trên canvas: hành tinh có vành đai, sao bay quanh,
tiên thạch, tàu không gian, sao băng, thanh nhạc kiểu YouTube và lời bài hát chạy theo nhạc.

## Chạy thử

Mở `index.html` qua một máy chủ tĩnh (để tải được nhạc và lời), ví dụ:

```
python3 -m http.server 8000
```

rồi vào http://localhost:8000

## Các file (đã bỏ khỏi kho công khai)

Vì kho này công khai, mình không đưa nhạc, lời bài hát và ảnh cá nhân lên. Muốn chạy đủ, bạn tự thêm cạnh `index.html`:

- `index.html` — toàn bộ trang (HTML, CSS, JS)
- `nhac.mp3` — nhạc nền
- `loi.lrc` — lời có mốc thời gian theo từng dòng (đổi `LYRIC_OFFSET` trong `index.html` nếu lời lệch nhịp)
- `card.jpg` — ảnh thẻ mở đầu

Kéo để xoay, cuộn hoặc chụm hai ngón để phóng to.
