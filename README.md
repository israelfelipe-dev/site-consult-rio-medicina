# Site da Dra. Camila Galvão (Cuidado integral)

Site estático, sem etapa de build. HTML, CSS e JS ficam em `index.html`; GSAP 3.12.7, ScrollTrigger e Lenis 1.3.4 são servidos de `/vendor`.

## Rodar localmente

```bash
python3 -m http.server 8080
# abra http://localhost:8080
```

(Use um servidor local: os caminhos começam com `/`, então abrir o arquivo direto no navegador não carrega as imagens.)

## Publicar

Cada push na branch `main` publica sozinho na Vercel.
Configuração do projeto na Vercel: Framework Preset **Other**, Build Command vazio, Output Directory `./`.

## Trocar a foto

Os arquivos ficam em `/img` (`camila-sobre-700.webp` e `camila-sobre-1200.webp`). Para trocar, gere as duas larguras em WebP com fundo transparente e mantenha os nomes.

## Pendências [CONFIRMAR]

Quando a cliente enviar CRM-SP e RQE, acrescente ao lado de "Médica neurologista" na seção Sobre e no rodapé.
O site é do serviço, não da médica: a marca é "Cuidado integral" e a Dra. Camila aparece na seção Sobre e como responsável técnica no rodapé. O nome aparece no cabeçalho, no menu, na abertura, no rodapé e no `og-image.jpg`.

## Imagens de banco
Fotos da Unsplash (licença Unsplash, uso comercial livre, sem atribuição obrigatória), tratadas nas cores do site:
- `img/maos-*.webp`: unsplash.com, photo-1773234005378-ceebf3c877b9
- `img/casa-*.webp`: unsplash.com, photo-1598414381594-18d86505f5d5
- `img/consultorio-*.webp`: unsplash.com, photo-1505751172876-fa1923c5c528
- `img/video-*.webp`: unsplash.com, photo-1622128133982-0a51da04f8d2
- `img/hero-cuidado-*.webp`: unsplash.com, photo-1706806593440-53c9dab6d39f
