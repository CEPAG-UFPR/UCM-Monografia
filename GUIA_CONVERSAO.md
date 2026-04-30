# Guia de Conversão: PHP para HTML - Monografia da Rede Topográfica UFPR

## Resumo das Alterações

Seu código PHP foi totalmente convertido para **HTML + JavaScript puro**, eliminando dependências de servidor:

### ✅ O que foi transformado:

| Funcionalidade PHP | Conversão HTML/JS |
|---|---|
| Autenticação de login | Removida (pode ser implementada com token em URL se necessário) |
| Conexão com banco de dados | Dados agora recebidos via parâmetros GET da URL |
| Geração de CAPTCHA em imagem | Validação CAPTCHA em JavaScript |
| QR Code gerado pelo servidor | QR Code gerado no cliente (JavaScript) |
| Requisição AJAX para log | Pode ser adicionado com fetch API se necessário |

---

## Como Usar a Página HTML

### 1. Publicar o arquivo

- Salve o arquivo `index.html` em um servidor web (pode ser o mesmo da UFPR ou qualquer hospedagem)
- Mantenha os arquivos CSS na pasta `css/`
- Mantenha as imagens na pasta `img/`

### 2. Gerar URL com parâmetros GET

Na página ArcGIS Online, configure o pop-up para gerar um link como este:

```
https://seu-dominio.com/index.html?identificacao=PONTO001&periodo=2024&localidade=Campus+Reitoria&tipo=Vértice&materializacao=Pino+de+Concreto&situacao=Bom+Estado&sistema_ref_terrestre_geo=SIRGAS+2000&latitude_dec=-25.4524&latitude_m_dp=0.010&longitude_dec=-49.2345&longitude_m_dp=0.010&elipsoide=GRS80&fonte_altitude_geometrica=GNSS&altitude_geometrica_m=920.50&altitude_geometrica_m_dp=0.015&fonte_ond_geoidal=EGM96&ond_geoidal_m=-3.50&ond_geoidal_m_dp=0.020&fonte_altitude_ortometrica=Trigonometria&altitude_ortometrica_m=917.00&altitude_ortometrica_m_dp=0.025&fonte_fator_conversao=Cálculo&fator_conversao_m=0.001&fator_conversao_m_dp=0.0005&fonte_altitude_normal=Modelo&altitude_normal_m=917.05&altitude_normal_m_dp=0.025&gravidade_mgal=977650.5&gravidade_mgal_dp=0.1&sistema_ref_terrestre_utm=SIRGAS+2000&utm_e=652345.10&utm_e_dp=0.015&utm_n=7181234.50&utm_n_dp=0.015&utm_fuso=22&utm_meridiano_central=-51&utm_cm=51&utm_k=0.9996&sistema_ref_terrestre_ptl=SIRGAS+2000&ptl_x_m=1000.00&ptl_x_dp_m=0.010&ptl_ori_x_m=650000.00&ptl_y_m=2000.00&ptl_y_dp_m=0.010&ptl_ori_y_m=7180000.00&ptl_z_m=920.50&ptl_z_dp_m=0.015&ptl_lat_ori_dec=-25.45&ptl_long_ori_dec=-49.23&ptl_alt_ori_m=920.00&ptl_descricao_origem=Origem+do+Sistema+Local&foto_detalhe=https://exemplo.com/detalhe.jpg&foto_geral=https://exemplo.com/geral.jpg
```

---

## Lista de Parâmetros GET

Todos os campos esperados (use conforme disponível em seu banco):

### Informações Gerais
- `identificacao` - Código do ponto
- `localidade` - Nome da localidade
- `tipo` - Tipo de ponto
- `periodo` - Período de coleta
- `materializacao` - Tipo de materialização
- `situacao` - Situação atual

### Coordenadas Geodésicas
- `sistema_ref_terrestre_geo` - Sistema de referência
- `latitude_dec` - Latitude em decimal
- `latitude_m_dp` - Desvio padrão da latitude
- `longitude_dec` - Longitude em decimal
- `longitude_m_dp` - Desvio padrão da longitude
- `elipsoide` - Elipsóide usado
- `fonte_altitude_geometrica` - Fonte da altitude geométrica
- `altitude_geometrica_m` - Altitude geométrica
- `altitude_geometrica_m_dp` - Desvio padrão
- `fonte_ond_geoidal` - Fonte da ondulação
- `ond_geoidal_m` - Ondulação geoidal
- `ond_geoidal_m_dp` - Desvio padrão
- `fonte_altitude_ortometrica` - Fonte da altitude ortométrica
- `altitude_ortometrica_m` - Altitude ortométrica
- `altitude_ortometrica_m_dp` - Desvio padrão
- `fonte_fator_conversao` - Fonte do fator
- `fator_conversao_m` - Fator de conversão
- `fator_conversao_m_dp` - Desvio padrão
- `fonte_altitude_normal` - Fonte da altitude normal
- `altitude_normal_m` - Altitude normal
- `altitude_normal_m_dp` - Desvio padrão
- `gravidade_mgal` - Valor da gravidade
- `gravidade_mgal_dp` - Desvio padrão

### Coordenadas UTM
- `sistema_ref_terrestre_utm` - Sistema de referência
- `utm_e` - Coordenada E
- `utm_e_dp` - Desvio padrão E
- `utm_n` - Coordenada N
- `utm_n_dp` - Desvio padrão N
- `utm_fuso` - Fuso UTM
- `utm_meridiano_central` - Meridiano central
- `utm_cm` - Convergência meridiana
- `utm_k` - Fator de escala

### Coordenadas PTL (Plano Topográfico Local)
- `sistema_ref_terrestre_ptl` - Sistema de referência
- `ptl_x_m` - Coordenada X
- `ptl_x_dp_m` - Desvio padrão X
- `ptl_ori_x_m` - Origem X
- `ptl_y_m` - Coordenada Y
- `ptl_y_dp_m` - Desvio padrão Y
- `ptl_ori_y_m` - Origem Y
- `ptl_z_m` - Coordenada Z
- `ptl_z_dp_m` - Desvio padrão Z
- `ptl_lat_ori_dec` - Latitude origem
- `ptl_long_ori_dec` - Longitude origem
- `ptl_alt_ori_m` - Altitude origem
- `ptl_descricao_origem` - Descrição da origem

### Fotos
- `foto_detalhe` - URL da foto em detalhe
- `foto_geral` - URL da foto geral

---

## Funcionalidades Mantidas

✅ **CAPTCHA** - Validação local em JavaScript antes de visualizar dados  
✅ **QR Code** - Gerado dinamicamente apontando para Google Maps  
✅ **Impressão/PDF** - Botão para imprimir ou salvar como PDF  
✅ **Responsivo** - Layout adapta a dispositivos móveis  
✅ **Estilo Visual** - Mantém design original com Bootstrap 5  
✅ **Tabelas Formatadas** - Mesma estrutura de cores e organização  

---

## Como Integrar com ArcGIS Online

### Opção 1: Popup Configurado Manualmente

1. Acesse seu webmapa no ArcGIS Online
2. Clique na camada (Rede Topográfica)
3. Clique em **"Configure popup"** (Configurar pop-up)
4. Crie um botão/link no pop-up com a URL da monografia
5. Use a sintaxe: `{identificacao}`, `{latitude_dec}`, etc. para inserir valores dos atributos

Exemplo no pop-up:
```html
<a href="https://seu-dominio.com/index.html?identificacao={identificacao}&latitude_dec={latitude}&longitude_dec={longitude}&periodo={periodo}..." 
   target="_blank" class="btn btn-primary">
   Ver Monografia
</a>
```

### Opção 2: URL Dinâmica Usando Expressão

Se usar a página em popup action, configure a ação com a URL completa incluindo todos os parâmetros.

---

## Testando Localmente

Para testar a página em seu computador:

```
1. Abra um terminal no diretório do projeto
2. Execute: python -m http.server 8000
3. Acesse: http://localhost:8000/index.html?identificacao=TESTE&latitude_dec=-25.45&longitude_dec=-49.23
```

Ou use o Live Server do VS Code.

---

## Diferenças Importantes

| Aspecto | PHP Original | HTML Novo |
|---|---|---|
| **Dependência de servidor** | PostgreSQL obrigatório | Dados via URL (cliente controla) |
| **Autenticação** | Login UFPR integrado | Removida (pode adicionar token) |
| **Logging** | AJAX para servidor | Pode usar Google Analytics ou similar |
| **CAPTCHA** | Imagem gerada no servidor | Validação JavaScript cliente |
| **QR Code** | API Google Charts | QRCode.js (biblioteca JS) |

---

## Próximos Passos (Opcionais)

1. **Adicionar Logging**: Use Google Analytics ou Matomo
2. **Token de Autenticação**: Adicione parâmetro `token` na URL para rastrear acessos
3. **Banco de Dados**: Se quiser manter servidor, crie um endpoint JSON que retorna dados baseado em `identificacao`
4. **Offline Support**: Use Service Workers para funcionar offline
5. **Exportação**: Adicionar botão para exportar monografia em JSON/PDF

---

## Suporte

Para dúvidas sobre integração com ArcGIS Online, consulte a documentação:
https://doc.arcgis.com/en/arcgis-online/

Desenvolvido pela Equipe do CEPAG - UFPR
