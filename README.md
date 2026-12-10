# Fabric Defect YOLO

API de detecção de defeitos em tecido. Recebe uma imagem, roda um modelo YOLO treinado em 14 classes de defeito têxtil e devolve em JSON a classe, a confiança e a caixa delimitadora (bounding box) de cada defeito encontrado.

Projeto avaliativo do Módulo 2 (Machine Learning e Visão Computacional, SENAI): detecção de objetos com YOLO servida por FastAPI.

**Status:** em desenvolvimento. As seções marcadas como *a definir* são preenchidas conforme as etapas são concluídas.

## Motivação

O dataset foi escolhido por ser aplicável ao escopo profissional do autor, que atua no segmento de sistemas e máquinas para a indústria têxtil. Inspeção de qualidade de tecido é uma etapa em que defeitos como furos, manchas e falhas de trama são hoje, em boa parte, identificados a olho nu. Um detector automático é o primeiro passo para apoiar essa inspeção.

## Dataset

| | |
|---|---|
| Nome | `textile-4ehk6` |
| Fonte | [Roboflow Universe, autor `hammy`](https://universe.roboflow.com/hammy/textile-4ehk6) |
| Tarefa | Detecção de objetos (bounding box), formato YOLO |
| Imagens | 1.733, todas 512x512 |
| Classes | 14 |
| Licença | CC BY 4.0 (atribuição ao autor `hammy`) |

### Classes

| id | Classe | Instâncias (total) |
|---|---|---|
| 0 | `Irregular hole` | 485 |
| 1 | `Round hole` | 675 |
| 2 | `Yarn pull tear` | 159 |
| 3 | `color_spot` | 50 |
| 4 | `foreign_object` | 73 |
| 5 | `horizontal line` | 168 |
| 6 | `horizontal_streak` | 37 |
| 7 | `knot` | 60 |
| 8 | `mis_pick` | 41 |
| 9 | `oil_line` | 12 |
| 10 | `slub_line` | 78 |
| 11 | `stain` | 840 |
| 12 | `warp_line` | 53 |
| 13 | `weft_line` | 106 |

O desbalanceio é alto: `stain` e `Round hole` concentram a maior parte das anotações, e `oil_line` tem 12. Classes com poucos exemplos tendem a ter AP (precisão média por classe) baixo; o resultado por classe aparece na seção de avaliação.

### Preparação dos dados

Os patches do dataset original vêm da mesma imagem-fonte e o split do Roboflow os separou entre treino, validação e teste: 190 de 625 fotos-base ficam em mais de um split, o que afeta 1.145 das 1.733 imagens (66%). Isso infla as métricas de validação e teste.

O split foi refeito por foto-base: as fotos-base são embaralhadas (seed 42) e divididas em 70/20/10, e todas as imagens de uma foto-base ficam no mesmo split. O sorteio é repetido até as 14 classes aparecerem em treino, validação e teste:

| Split | Imagens |
|---|---|
| train | 1.221 |
| valid | 377 |
| test | 135 |

Depois da correção, 0 fotos-base e 0 arquivos idênticos (MD5) ficam em mais de um split. Limite do método: só os recortes `NNN_patchX-Y` têm foto-base identificável pelo nome; quadros quase idênticos das outras famílias de arquivo podem seguir em splits diferentes. O passo a passo, com os testes e gráficos, está em [notebooks/Henrique_Tamaki_Fabric_Defect_YOLO.ipynb](notebooks/Henrique_Tamaki_Fabric_Defect_YOLO.ipynb). Todo o código do projeto fica nesse notebook único.

O dataset não está no repositório. Para reproduzir, baixe `textile-4ehk6` versão 1 em formato YOLOv8 no Roboflow Universe, extraia em `Dataset/` e rode o notebook. O download manual é o único caminho: o notebook traz o passo a passo e confere a estrutura da pasta antes de seguir.

## Modelo

- **Versão do YOLO:** *a definir* (Ultralytics, treino no Colab/Kaggle com GPU).
- **Justificativa:** *a definir*.
- **Métricas no split de teste (mAP50, mAP50-95, precisão, recall por classe):** *a definir*.

## Instalação

Requer Python 3.10 ou superior.

```bash
pip install -r requirements.txt
```

O `requirements.txt` e o arquivo de pesos (`best.pt`) serão adicionados com a API. *A definir.*

## Executando a API

```bash
cd app
uvicorn main:app --reload
```

A documentação interativa (Swagger) fica em `http://127.0.0.1:8000/docs`.

### Endpoint

`POST /detect` recebe uma imagem JPEG ou PNG no campo `file` (`multipart/form-data`) e devolve as detecções. A resposta não inclui a imagem desenhada.

```bash
curl -X POST "http://127.0.0.1:8000/detect" -F "file=@tecido.jpg"
```

### Exemplo de resposta

Os valores abaixo são ilustrativos do formato.

```json
{
  "status": "success",
  "detections": [
    {
      "class_name": "Round hole",
      "confidence": 0.92,
      "box": { "x_min": 150, "y_min": 200, "x_max": 250, "y_max": 300 }
    },
    {
      "class_name": "stain",
      "confidence": 0.85,
      "box": { "x_min": 40, "y_min": 50, "x_max": 100, "y_max": 120 }
    }
  ]
}
```

Imagem sem defeitos detectados retorna `"detections": []`. Arquivo que não seja JPEG ou PNG retorna erro 4xx.

## Organização do projeto

- **Trello (público):** https://trello.com/b/TKhGbGvY
- **Git:** branch `main` com o código final, `develop` para integração e uma branch `feature/*` por tarefa, a partir da `develop`.

## Créditos

- Dataset `textile-4ehk6`: autor `hammy`, Roboflow Universe, licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Modelo base: [Ultralytics YOLO](https://github.com/ultralytics/ultralytics).
- API: [FastAPI](https://fastapi.tiangolo.com/).
