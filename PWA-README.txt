DATA MASTERY

Arquivo principal: index.html
PWA: manifest.json + sw.js

Uso simples:
1) Abra index.html no Android/Chrome para usar o aplicativo offline após carregá-lo.
2) Para instalação como PWA, sirva os 3 arquivos pela mesma origem em HTTPS (ou localhost) e abra no Chrome.
3) Os dados de estudo são armazenados localmente via localStorage.

Observação: Service Workers exigem uma origem suportada; por isso o index.html detecta file:// e não tenta registrar o worker nesse caso.
