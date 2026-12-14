# Ideogram 4.6 dev · Image Editing Test / Görsel Düzenleme Testi

20 plain-sentence edits on 11 images, with saved results, difference maps and a scoring sheet.
11 görsel üzerinde düz cümleyle 20 düzenleme; sonuçlar, fark haritaları ve puanlama tablosu.

Notebook: [ideogram46_edit_benchmark.ipynb](ideogram46_edit_benchmark.ipynb) (explanations in Turkish and English / açıklamalar Türkçe ve İngilizce)

**Tested / Denenen:** Google Colab, NVIDIA L4 (High-RAM), original bf16 weights with model CPU offload. The ComfyUI/GGUF path is untested / ComfyUI/GGUF yolu denenmedi.

**Token:** store it as the `HF_TOKEN` secret, never in a cell. / Token'ı `HF_TOKEN` secret'ı olarak saklayın, hücreye yazmayın.

**Before you commit / Paylaşmadan önce:** clear all outputs; they can contain your account name, file paths and images. / Tüm çıktıları temizleyin; hesap adı, dosya yolu ve görsel içerebilir.

**Licence / Lisans:** model weights are under the Ideogram 4.6 Non-Commercial licence. / Model ağırlıkları Ideogram 4.6 Non-Commercial lisansı altındadır.
