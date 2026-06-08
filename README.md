# 44MIDIA

Empresa digital — produção de conteúdo, anúncios virais e automação com IA.

---

## O que tem aqui

```
44midia/
├── projetos/
│   └── viralads/        # Curso: Anúncios Virais com IA
├── skills/
│   └── ads-skill/       # Skill Claude Code: desconstrução e geração de UGC ads
├── agentes/             # (em construção)
└── tools/               # (em construção)
```

---

## Projeto: ViralAds

Curso completo de como **encontrar, desconstruir e recriar anúncios que vendem** usando IA.

**Método:** caçar → estudar → lançar. Copie o que já funciona, troque só as variáveis.

| Trilha | Tema |
|---|---|
| T1 · Fundamentos | Por que UGC vende mais, mentalidade do caçador, ciclo de vida do anúncio |
| T2 · Caçar | Bibliotecas Meta + TikTok, os 4 sinais de um campeão, download |
| T3 · Desconstruir | As 5 dimensões, análise quadro a quadro, catalogar padrões |
| T4 · Criar | Fluxo com IA, ator e voz, realismo, variações e segurança |

4 trilhas · 12 módulos · HTML estático (sem build, abre direto no navegador)

**Próximo passo:** ativar GitHub Pages em `Settings → Pages → Source: main / root` para publicar em `diegosouzaaaa.github.io/44midia/`

---

## Skill: ads-skill

Skill do Claude Code que faz duas coisas:

1. **Desconstrói** um anúncio viral concorrente — frame a frame, linha a linha — e gera um prompt de recriação trocando só as variáveis da marca.
2. **Gera** o anúncio recriado via API Arcads, aceitando imagem, áudio, vídeo ou ator.

### Gatilhos (fale naturalmente)

> "analisa esse anúncio", "desconstrua esse vídeo", "recria esse ad do concorrente", "faz um UGC como esse", "Arcads", "talking actor ad"

### Configuração

```bash
# 1. Preencher chave da API
# Obtenha em: https://app.arcads.ai/settings/api  (plano Pro)
nano skills/ads-skill/.env
# ARCADS_API_KEY=sua_chave_aqui

# 2. Testar conexão
bash skills/ads-skill/scripts/arcads_check.sh
# Resposta esperada: OK - connection verified.
```

### Scripts disponíveis

| Script | O que faz |
|---|---|
| `arcads_check.sh` | Verifica se a API key funciona |
| `arcads_analyze.sh <video.mp4>` | Extrai frames + áudio + stub de análise |
| `arcads_actors.sh` | Lista atores disponíveis (Douglas, Olivia…) |
| `arcads_upload.sh <arquivo>` | Faz upload e retorna a URL |
| `arcads_generate.sh` | Gera vídeo com imagem / vídeo de referência |
| `arcads_talking.sh` | Gera com ator nomeado + script + voz opcional |
| `arcads_status.sh <id>` | Consulta status de um job |

### Fluxo principal

```
1. Você passa um MP4 concorrente (ou URL da Meta Ad Library)
2. Claude extrai frames + áudio automaticamente
3. Claude preenche a análise: hook / show / prova / CTA
4. Claude propõe o script recriado com as variáveis da sua marca
5. Você aprova → Claude gera via Arcads
6. Vídeo salvo em: skills/ads-skill/output/
```

---

## Próximos passos

### Agora (desbloqueiam tudo)
- [ ] Preencher `ARCADS_API_KEY` em `skills/ads-skill/.env`
- [ ] Rodar `arcads_check.sh` para confirmar conexão
- [ ] Ativar GitHub Pages para publicar o curso ViralAds

### Em breve
- [ ] Popular `agentes/` — agente de pesquisa de ads concorrentes
- [ ] Popular `tools/` — ferramentas de download de vídeos (yt-dlp, gallery-dl)
- [ ] Criar segunda skill: geração de copy para Meta Ads
- [ ] Conectar n8n para automação do pipeline de análise

### Futuro
- [ ] Dashboard de ads analisados (Supabase + interface web)
- [ ] Agente autônomo que monitora bibliotecas de ads e alerta sobre novos campeões
- [ ] Integração com Evolution API (WhatsApp) para receber vídeos pelo celular e analisar
