# SIGAA-UnB Scraper
Web scraping do SIGAA-UnB, com foco na captura de dados públicos relacionados a matrículas, currículos de cursos de graduação e eventos de extensão.

## Como rodar

Requer Python 3 e Google Chrome. O driver do navegador é baixado automaticamente pelo Selenium.

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks
```

- `sigaa_scraping-oferta.ipynb`: turmas ofertadas por departamento.
- `sigaa_scraping-estruturas.ipynb`: cursos e estruturas curriculares. É um notebook exploratório, então as células não rodam todas em sequência.

Um exemplo do resultado está em `data/disciplinas_turmas-2022.2.csv`. A coleta depende do HTML do SIGAA de 2022/2023 e pode precisar de ajustes se o site mudou.

---

> **Sobre esta versão:** o projeto original foi feito sem IA. Em 24/12/2026, o repositório foi revitalizado com auxílio de IA (Claude). [Ver a versão original](https://github.com/ciriatico/SIGAA-UnB-Scraper/tree/v1.0.0).
>
> O que a IA fez:
> - Atualizou a abertura do navegador para o Selenium 4, sem baixar o driver à mão.
> - Adicionou `requirements.txt` e instruções. A coleta não foi testada de novo no site do SIGAA.
