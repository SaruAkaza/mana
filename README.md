<p align="center">
  <a href="https://mana.ifbsistemas.cloud/"><img src="imagens/capa.png" width="100%" alt="Maná: conheça a Bíblia um pouco a cada dia. Telas do aplicativo no computador e no celular." /></a>
</p>

<h1 align="center">Maná</h1>

<p align="center">
  Aplicativo web para conhecer a Bíblia um pouco a cada dia, com lições curtas, exercícios e acompanhamento de um líder.
</p>

<p align="center">
  <a href="https://mana.ifbsistemas.cloud/"><strong>Abrir o Maná</strong></a>
</p>

> Este repositório é a apresentação do projeto. O código-fonte é privado. As imagens usam contas e nomes fictícios.

## O problema

Muita gente quer ler a Bíblia, mas não sabe por onde começar e perde o ritmo. E quem acompanha essas pessoas na igreja nem sempre percebe quando alguém travou ou precisa de ajuda.

O Maná trata dos dois lados: dá um passo pequeno por dia a quem está aprendendo e mostra ao líder quem precisa de uma conversa.

## Para quem aprende

- **Trilha com 51 lições** em 15 unidades, com três níveis de dificuldade e seis formatos de exercício.
- **Devocional** com os 66 livros da Bíblia, para registrar uma reflexão por dia.
- **Revisão dos erros**, desafio do dia, desafio da semana e selos.
- **Uma ovelhinha que cresce** com os dias de estudo e ganha itens inspirados em passagens bíblicas.
- **Funciona como aplicativo:** instala no celular, continua sem internet e envia lembretes.

<p align="center">
  <img src="imagens/cel-jornada.png" width="24%" alt="Tela inicial no celular, com a jornada e a ovelhinha." />
  <img src="imagens/cel-licao.png" width="24%" alt="Leitura de uma lição no celular." />
  <img src="imagens/cel-pergunta.png" width="24%" alt="Pergunta de revisão feita por um personagem bíblico." />
  <img src="imagens/cel-roupa.png" width="24%" alt="Guarda-roupa da ovelhinha no tema escuro." />
</p>

<p align="center">
  <img src="imagens/conquistas.png" width="100%" alt="Tela de conquistas, com o desafio da semana e os selos da trilha." />
</p>

## Para quem acompanha

O líder vê somente as pessoas ligadas a ele e o que elas escolheram compartilhar. O painel destaca quem pediu ajuda, quem ficou com dúvida e quem parou, com uma sugestão de como se aproximar.

<p align="center">
  <img src="imagens/lider.png" width="100%" alt="Painel do líder com alunos fictícios e sugestões de acompanhamento." />
</p>

## Como funciona por dentro

```mermaid
flowchart LR
  A[App no navegador<br/>funciona sem internet] -->|HTTPS| B[API em Node.js]
  L[Painel do líder] --> B
  D[Painel da administração] --> B
  B --> P[(PostgreSQL)]
  B --> N[Lembretes no celular]
  B --> G[Entrada com Google]
  P --> K[Cópia de segurança cifrada]
```

| Desafio | Solução |
| --- | --- |
| Estudar sem internet | O progresso fica no aparelho e é enviado quando a conexão volta. |
| Usar dois aparelhos na mesma conta | O servidor recusa a gravação antiga, e o app junta os dois progressos. |
| Atender várias igrejas em um só servidor | A igreja é identificada pelo endereço, e as consultas filtram os dados por ela. |
| Proteger reflexões pessoais | Os textos são cifrados no banco com AES-256-GCM. |
| Não perder dados | O sistema prepara cópias de segurança cifradas do banco. |

**Tecnologias:** JavaScript, HTML, CSS, Node.js 22, PostgreSQL 16, Docker, PWA e Web Push. A interface não usa framework.

**Testes:** 154 testes automatizados, além de testes de integração com PostgreSQL.

## Como foi desenvolvido

Defini o produto, as regras e as prioridades, revisei as entregas e desenvolvi com apoio de IA (Claude). As decisões e as mudanças de cada versão ficam registradas no repositório privado.

## Situação

O Maná está no ar. O suporte a várias igrejas chegou na versão 1.31.0, em dezembro de 2026.

## Quer o Maná na sua igreja?

Cada igreja pode ter o próprio endereço, nome e cores, com painel para a administração e para os líderes. As contas e as reflexões de uma igreja ficam separadas das outras.

O uso por igrejas e empresas é combinado diretamente comigo. [Fale comigo no LinkedIn](https://www.linkedin.com/in/matheus-izaias-elidio-moreira-757306234/) para ver uma demonstração.

---

© 2026 Matheus Izaias. Todos os direitos reservados. Veja [LICENSE](LICENSE).
