# Detecção e Análise Computacional de Plumas

Projeto desenvolvido na disciplina de **Modelagem Computacional**, com o objetivo de detectar, segmentar e analisar a evolução visual de plumas em vídeos utilizando técnicas de visão computacional e dados meteorológicos.

O projeto combina modelos de detecção e segmentação de imagens com análise geométrica, temporal e integração de dados ambientais do Copernicus ERA5.

---

## Objetivos e perguntas de pesquisa

Desenvolver um fluxo computacional capaz de:

- Detectar regiões ocupadas por plumas em imagens e vídeos;
- Segmentar a forma visível da pluma;
- Extrair características geométricas, como área aparente, largura, altura, centroide e orientação;
- Acompanhar as mudanças dessas características ao longo de uma sequência de imagens;
- Integrar observações visuais a dados meteorológicos;
- Comparar o deslocamento aparente da pluma com as condições de vento;
- Avaliar o desempenho e as limitações das técnicas utilizadas.

A partir dos métodos implementados, foram consideradas as seguintes questões:

1. **Detecção:** o modelo YOLO11n é capaz de identificar a pluma de fumaça nas imagens analisadas?
2. **Segmentação:** o SAM 2.1 consegue representar a forma visível da pluma de maneira consistente?
3. **Análise geométrica e temporal:** como a área aparente, as dimensões, a orientação e o centroide da pluma variam ao longo dos frames?

As análises são realizadas considerando as limitações dos dados disponíveis, especialmente a resolução temporal e espacial das informações meteorológicas e a ausência de calibração da câmera para conversão das medidas em grandezas físicas.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal do projeto |
| YOLO11n | Detecção da pluma |
| SAM 2.1 | Segmentação das regiões ocupadas pela pluma |
| OpenCV | Processamento e manipulação de imagens e vídeos |
| NumPy e Pandas | Manipulação e análise dos dados |
| Matplotlib | Visualização dos resultados |
| Copernicus ERA5 | Obtenção de variáveis meteorológicas |
| Google Colab | Ambiente de execução dos experimentos |

## Fluxo de desenvolvimento

O projeto foi organizado em etapas complementares.

### 1. Preparação dos dados

O vídeo utilizado foi processado para a extração de quadros, com organização das imagens e respectivos metadados.

Foram extraídos **153 quadros**, utilizados nas etapas seguintes de segmentação, preparação do conjunto de dados e análise temporal.

https://github.com/user-attachments/assets/070dae11-9d42-469c-a841-ada5f0f1681e

### 2. Segmentação com SAM 2.1

Foi utilizado o modelo SAM 2.1 para gerar máscaras correspondentes às regiões visualmente identificadas como plumas.

As máscaras foram utilizadas para:
- Representar a região ocupada pela pluma;
- Gerar sobreposições para inspeção visual;
- Extrair características geométricas;
- Produzir anotações utilizadas na preparação do conjunto de treinamento do YOLO.

As máscaras automáticas foram consideradas estimativas da região segmentada, sujeitas a limitações em contornos difusos e regiões de baixo contraste.

**Máscaras:**
<p align="center">
  <img width="30%" src="https://github.com/user-attachments/assets/6d756801-71a5-4db7-859e-6540c40b315c" />
  <img width="30%" src="https://github.com/user-attachments/assets/d30f8173-1f07-4715-8dc3-f681b7bb8628" />
  <img width="30%" src="https://github.com/user-attachments/assets/865506be-7d8b-4bb3-a9dc-fa62415ef615" />
</p>

**Sobreposições:**
<p align="center">
    <img width="30%" src="https://github.com/user-attachments/assets/f54de694-c666-4ed4-8711-b6b2f91f9455" />
    <img width="30%" src="https://github.com/user-attachments/assets/3a19b394-7896-4a60-93b8-159e0e89e314" />
    <img width="30%" src="https://github.com/user-attachments/assets/f77d46cc-9f8d-4410-9a62-28aa9d7be6f8" />
</p>

### 3. Preparação do conjunto de dados

A partir dos quadros e das máscaras geradas, foi construído um conjunto de dados no formato YOLO.

A divisão utilizada foi:

| Conjunto | Imagens | Percentual aproximado |
|---|---:|---:|
| Treinamento | 110 | 71,9% |
| Validação | 13 | 8,5% |
| Teste | 30 | 19,6% |
| **Total** | **153** | **100%** |

As anotações foram derivadas das máscaras do SAM 2.1, utilizando caixas delimitadoras (*bounding boxes*) para representar as regiões ocupadas pela pluma.

### 4. Detecção com YOLO11n

Foi treinado o modelo YOLO11n para identificar a classe `pluma`.

Configuração principal do treinamento:

- Modelo: YOLO11n;
- Resolução de entrada: 640 × 640 pixels;
- Número máximo de épocas: 50;
- Batch size: 8;
- Early stopping: paciência de 15 épocas;
- Semente aleatória: 42;
- Ambiente: Google Colab com GPU NVIDIA Tesla T4.

O treinamento foi interrompido antecipadamente pelo mecanismo de *early stopping*, com melhor resultado registrado na época 25.

### 5. Análise geométrica e temporal

A partir das máscaras segmentadas, foram extraídas características visuais da pluma ao longo dos quadros:

- Área aparente em pixels;
- Largura e altura aparentes;
- Razão entre largura e altura;
- Centroide;
- Orientação principal;
- Proporção da imagem ocupada pela pluma.

Essas informações foram organizadas em séries temporais para observar as mudanças de forma, tamanho e posição da região segmentada.

As medidas representam projeções na imagem e não dimensões físicas reais, uma vez que não foi realizada calibração espacial da câmera.

<p align="center">
    <img width="30%" src="https://github.com/user-attachments/assets/49bc1e60-fd3a-45cd-9253-42540f86cb08" />
    <img width="30%" src="https://github.com/user-attachments/assets/28c8570c-9016-46b6-9fec-466aa3dae73e" />
    <img width="30%" src="https://github.com/user-attachments/assets/70c0b927-8dc3-45a2-9e7e-50067bd7f4a4" />
</p>

### 6. Integração com dados meteorológicos ERA5

Foram utilizados dados do Copernicus ERA5 para obter informações meteorológicas associadas à localização e ao horário da gravação.

Entre as variáveis analisadas estão:

- Componentes do vento (u e v);
- Velocidade e direção do vento;
- Temperatura do ar;
- Temperatura do ponto de orvalho;
- Altura da camada limite atmosférica.

Os dados meteorológicos foram associados às observações visuais considerando a referência temporal UTC e a localização da área observada.

A comparação permite investigar a compatibilidade entre a direção de deslocamento aparente da pluma e as condições de vento.

---

## Resultados

### Avaliação do detector YOLO11n

No conjunto de teste, foram obtidas as seguintes métricas:

| Métrica | Resultado |
|---|---:|
| Precisão (Precision) | 1,000 |
| Revocação (Recall) | 0,885 |
| mAP@50 | 1,000 |
| mAP@50-95 | 0,517 |

Os resultados indicam bom desempenho na identificação da classe pluma. Entretanto, a diferença entre o mAP@50 e o mAP@50-95 evidencia limitações na precisão da localização das caixas delimitadoras em critérios mais rigorosos de sobreposição.

A inspeção visual das predições também demonstrou que o modelo consegue identificar a pluma em quadros consecutivos, embora algumas caixas incluam regiões externas à fumaça.

<p align="center">
    <img width="300" height="539" alt="frame_0117" src="https://github.com/user-attachments/assets/23622c0c-2f46-4d29-88f2-ccf6827a9c8b" />
</p>
### Segmentação e caracterização

A segmentação com SAM 2.1 permitiu obter máscaras para os 153 quadros analisados. As máscaras serviram de base para a extração das características geométricas e para a observação da evolução visual da pluma.

### Análise meteorológica

A integração com o ERA5 permitiu relacionar as observações do vídeo a condições meteorológicas da região e do horário analisados. Essa comparação é interpretada como uma análise contextual, considerando as diferenças de escala entre os dados meteorológicos e as imagens.

---

## Estrutura do projeto

A organização dos arquivos e resultados segue, de forma geral, a seguinte estrutura:

```text
projeto_pluma/
│
├── dados/
│   ├── dataset_yolo/
│   ├── era5/
│   ├── frames/
│   ├── video_sam/
│   └── videos/
│
├── modelos/
│   ├── pesos_yolo/
│   └── treinamentos_yolo/
│
├── notebooks/
    └── notebooks de preparação, treinamento e análise
│
└── resultados/
│   ├── analise_geometrica_temporal/
│   ├── analise_integrada_era5/
│   ├── avaliacao_yolo/
│   ├── integracao_era5_revisao/
│   ├── mascaras_sam21/
│   ├── refinamento_manual/
│   ├── sobreposicoes_sam21/
│   ├── validacao_mascaras/
│   └── analise_temporal_sam21.csv
```

A estrutura acima representa a organização lógica dos dados e resultados. Os arquivos de entrada, pesos e resultados podem ser armazenados separadamente, conforme sua disponibilidade e tamanho.

---

## Execução

Os experimentos foram desenvolvidos em notebooks Python, utilizando o Google Colab e armazenamento no Google Drive.

Para reproduzir o fluxo, recomenda-se executar as etapas na seguinte ordem:

1. Preparação e extração dos quadros do vídeo;
2. Segmentação das imagens com SAM 2.1;
3. Preparação do conjunto de dados no formato YOLO;
4. Treinamento e avaliação do YOLO11n;
5. Análise geométrica e temporal das máscaras;
6. Integração e análise dos dados meteorológicos ERA5.

As dependências e os caminhos dos arquivos devem ser configurados conforme o ambiente de execução. Os pesos dos modelos e os dados necessários também precisam estar disponíveis.

---

## Limitações

Algumas limitações devem ser consideradas na interpretação dos resultados:

- O conjunto de dados foi construído a partir de um único vídeo, restringindo a diversidade de cenários;
- As anotações utilizadas no treinamento do YOLO foram derivadas das máscaras automáticas do SAM 2.1;
- As métricas do detector representam sua concordância com essas anotações, não uma avaliação totalmente independente da identificação da pluma;
- A divisão dos dados em quadros de uma mesma sequência pode manter similaridades entre treinamento, validação e teste;
- As características geométricas são medidas aparentes em pixels, sem conversão para dimensões físicas;
- Os dados do ERA5 possuem resolução espacial e temporal mais grosseira que a do vídeo e não representam necessariamente as condições locais exatas;
- A compatibilidade entre a direção do vento e o deslocamento visual não comprova uma relação causal.

## Considerações finais

O projeto desenvolveu um fluxo computacional que integra detecção de objetos, segmentação de imagens, análise geométrica e temporal e dados meteorológicos.

A combinação do YOLO11n com o SAM 2.1 permitiu identificar e caracterizar visualmente a pluma ao longo de uma sequência de imagens. A integração com o ERA5 ampliou a análise ao possibilitar a comparação das observações com as condições meteorológicas associadas à região e ao horário da gravação.

Os resultados demonstram a viabilidade da abordagem proposta para a caracterização visual de plumas, ao mesmo tempo que evidenciam a importância de considerar as limitações das anotações automáticas, da resolução das imagens e dos dados ambientais.

---

## Apresentação em vídeo

https://youtu.be/_QTAYtwgRlQ?si=yt7kc4Dn7msSb7-l

---

## Autores

* **Letícia Vieira França**
* **Victor Yo Yin Oliveira**
