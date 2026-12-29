# Treino maratona POA

App de corrida para a Maratona Internacional de Porto Alegre: plano de 23 semanas, provas no caminho, análise de cada treino e gráficos de evolução. Cada treino aceita o arquivo da corrida exportado do Garmin Connect (original, TCX, GPX ou CSV) e atualiza o status e a previsão para a prova. Cada treino também gera um arquivo FIT com etapas e ritmos para o relógio. A análise é feita no próprio aparelho, com base no plano, no ritmo, na FC e no esforço.

A aba de musculação está desligada. Para trazê-la de volta, troque `MUSC=false` por `MUSC=true` em `index.html`.

É um site estático, sem servidor e sem instalação de pacotes. Todo o app está em `index.html`.

## Colocar no ar

1. No repositório, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Abra o endereço que aparecer e adicione à tela inicial do celular.

## Onde ficam os dados

Os registros ficam só no navegador do aparelho e nunca são enviados ao GitHub. Não sincronizam entre aparelhos. Em **Ajustes → Copiar meus dados** e **Restaurar dados** você faz backup ou leva tudo para outro aparelho.

Não coloque backups nem arquivos do Garmin neste repositório.
