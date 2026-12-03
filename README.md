# BSCScan-DiscordBOT

Bot Discord berbasis Python untuk mengambil informasi token BSC dari BSCScan dan menampilkannya secara real-time di Discord.

## Author

- Nicolas Fernandez Sanz

## Instalasi

1. Buat bot di [Discord Developer Portal](https://discord.com/developers/applications) dan undang ke server Discord Anda (tidak memerlukan izin khusus; disarankan membuat role tersendiri).
2. Isi token bot, kontrak token BSC, dan nama token pada file `config.env` sesuai format template (mendukung lebih dari satu bot sekaligus; jangan commit token asli).
3. Pasang dependensi Python (dikembangkan dengan Python 3.10):

```bash
pip install -r requirements.txt
```

## Menjalankan Bot

```bash
python main.py
```
