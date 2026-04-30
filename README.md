# Monografia da Rede Topográfica UFPR

Aplicação em HTML, CSS e JavaScript para exibir a monografia de um ponto da Rede Topográfica da UFPR a partir de parâmetros enviados na URL.

O arquivo principal do projeto é [index.html](index.html). Ao abrir a página, ela lê os parâmetros da query string, monta as seções com os dados do ponto, gera um QR Code para a localização no Google Maps e oferece opções de impressão.

## Principais recursos

- Exibição de dados gerais do ponto.
- Exibição de coordenadas geodésicas, UTM e PTL.
- Renderização de fotos de detalhe e geral.
- QR Code com link para a localização no Google Maps.
- Botões de impressão com dois modos: compacto e legível.
- Layout responsivo para desktop, tablet e celular.

## Estrutura do projeto

- [index.html](index.html) - página principal da monografia.
- [teste.html](teste.html) - página auxiliar com exemplos de URLs.
- [css/](css) - folhas de estilo do projeto.
- [img/](img) - logotipos e imagens utilizadas na interface.
- [.github/workflows/deploy-dev.yml](.github/workflows/deploy-dev.yml) - automação de deploy para ambiente de desenvolvimento.

## Como usar

Abra [index.html](index.html) com uma URL contendo os parâmetros desejados. O único parâmetro obrigatório é `identificacao`.

Exemplo mínimo:

```text
index.html?identificacao=PONTO001&latitude_dec=-25.4524&longitude_dec=-49.2345
```

Exemplo mais completo:

```text
index.html?identificacao=PONTO001&periodo=2024&localidade=Campus+Reitoria&tipo=Vértice&materializacao=Pino+de+Concreto&situacao=Bom+Estado&latitude_dec=-25.4524&longitude_dec=-49.2345
```

## Parâmetros aceitos

### Informações gerais

- `identificacao`
- `localidade`
- `tipo`
- `periodo`
- `materializacao`
- `situacao`

### Coordenadas geodésicas

- `sistema_ref_terrestre_geo`
- `latitude_dec`
- `latitude_m_dp`
- `longitude_dec`
- `longitude_m_dp`
- `elipsoide`
- `fonte_altitude_geometrica`
- `altitude_geometrica_m`
- `altitude_geometrica_m_dp`
- `fonte_ond_geoidal`
- `ond_geoidal_m`
- `ond_geoidal_m_dp`
- `fonte_altitude_ortometrica`
- `altitude_ortometrica_m`
- `altitude_ortometrica_m_dp`
- `fonte_fator_conversao`
- `fator_conversao_m`
- `fator_conversao_m_dp`
- `fonte_altitude_normal`
- `altitude_normal_m`
- `altitude_normal_m_dp`
- `gravidade_mgal`
- `gravidade_mgal_dp`

### Coordenadas UTM

- `sistema_ref_terrestre_utm`
- `utm_e`
- `utm_e_dp`
- `utm_n`
- `utm_n_dp`
- `utm_fuso`
- `utm_meridiano_central`
- `utm_cm`
- `utm_k`

### Coordenadas PTL

- `sistema_ref_terrestre_ptl`
- `ptl_x_m`
- `ptl_x_dp_m`
- `ptl_ori_x_m`
- `ptl_y_m`
- `ptl_y_dp_m`
- `ptl_ori_y_m`
- `ptl_z_m`
- `ptl_z_dp_m`
- `ptl_lat_ori_dec`
- `ptl_long_ori_dec`
- `ptl_alt_ori_m`
- `ptl_descricao_origem`

### Fotos

- `foto_detalhe`
- `foto_geral`

## Teste local

Você pode testar a página localmente com um servidor simples:

```bash
python -m http.server 8000
```

Depois acesse:

```text
http://localhost:8000/index.html?identificacao=TESTE&latitude_dec=-25.45&longitude_dec=-49.23
```

Também é possível usar [teste.html](teste.html), que contém exemplos prontos e um gerador simples de URL.

## Publicação no GitHub Pages

Para publicar em https://cepag-ufpr.github.io/UCM-Monografia/:

1. Envie os arquivos do projeto para o repositório.
2. Garanta que [index.html](index.html) esteja na raiz do repositório.
3. Mantenha as pastas [css](css) e [img](img) junto do arquivo principal.
4. Em Settings > Pages, ative o GitHub Pages a partir da branch desejada.
5. Abra a URL do Pages para confirmar o carregamento da página.

## Observações

- O QR Code é gerado no navegador e aponta para o Google Maps com base em `latitude_dec` e `longitude_dec`.
- As imagens do cabeçalho usam arquivos locais da pasta [img](img).
- Se algum parâmetro não for enviado, a página mostra `N/D` no campo correspondente.

## Licença

Definida pelo repositório ou pela instituição mantenedora.

