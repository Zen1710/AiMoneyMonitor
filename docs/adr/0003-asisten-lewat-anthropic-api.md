# Asisten memakai Anthropic API langsung

Asisten memanggil model Claude lewat SDK resmi `@anthropic-ai/sdk`, tanpa perantara seperti OpenRouter. Strict tool use menjamin input tool sesuai schema, prompt caching memurahkan system prompt dan daftar tool, dan data API tidak dipakai untuk training secara default, yang penting untuk data keuangan.

## Considered Options

- OpenRouter: bebas ganti model lewat satu key, tapi menambah perantara dan kebijakan data bergantung pada provider di belakangnya.
- Gemini API langsung: tier gratisnya boleh memakai data untuk memperbaiki produk Google.

## Consequences

Model spesifik dipilih lewat uji dengan contoh chat Indonesia dan disimpan di satu konstanta. Dengan budget $1-3/bulan, hanya model kelas Haiku yang masuk hitungan.
