# 🌟 Show do Espiritismo - Quiz Interativo

![Version](https://img.shields.io/badge/version-2.0-purple)
![License](https://img.shields.io/badge/license-MIT-blue)
![PWA](https://img.shields.io/badge/PWA-enabled-green)

Quiz interativo educacional baseado em **O Livro dos Espíritos** de Allan Kardec, com interface moderna e sons zen relaxantes.

---

## ✨ Características

### 🎮 Gameplay
- ✅ **3 níveis de dificuldade** (Fácil, Normal, Difícil)
- ✅ **Sistema de pontuação** progressivo
- ✅ **Perguntas por capítulo** ou modo aleatório
- ✅ **Feedback visual imediato** com animações
- ✅ **Barra de progresso** em tempo real

### 🎨 Interface
- ✅ **Design moderno e elegante**
- ✅ **Tema dark** com gradientes roxo/violeta
- ✅ **Animações suaves** e transições fluidas
- ✅ **Responsivo** - funciona em mobile e desktop
- ✅ **Tipografia premium** (Google Fonts)

### 🔊 Sistema de Áudio
- ✅ **5 sons zen premium**:
  - 🎵 Música ambiente de meditação (loop)
  - 🔔 Taça tibetana (resposta correta)
  - 🔕 Sino grave (resposta errada)
  - 🎼 Transição suave entre perguntas
  - 🎺 Sinos de vitória (fim de jogo)
- ✅ **Controle on/off** de áudio

### 📊 Estatísticas
- ✅ **Total de partidas jogadas**
- ✅ **Recorde pessoal** (high score)
- ✅ **Jogos perfeitos** (100% acertos)
- ✅ **Dados salvos** localmente no navegador

### 📱 PWA (Progressive Web App)
- ✅ **Instalável** como app nativo
- ✅ **Funciona offline** após primeira visita
- ✅ **Ícone na tela inicial**
- ✅ **Experiência de app completo**

### 📤 Compartilhamento
- ✅ **Otimizado para WhatsApp**
- ✅ **Texto formatado** com emojis
- ✅ **Estatísticas da partida**
- ✅ **Fallback para clipboard**

---

## 🚀 Como Usar

### Opção 1: Uso Direto (Recomendado)
1. Coloque todos os arquivos em um servidor web ou hospedagem
2. Acesse pelo navegador
3. Pronto! O jogo carregará automaticamente

### Opção 2: Uso Local
1. Abra o arquivo `index.html` diretamente no navegador
2. **Nota**: Algumas funcionalidades podem não funcionar localmente (Service Worker, por exemplo)

### Opção 3: Servidor Local
```bash
# Com Python 3
python -m http.server 8000

# Com Node.js (npx)
npx http-server -p 8000

# Com PHP
php -S localhost:8000
```

Depois acesse: `http://localhost:8000`

---

## 📦 Estrutura de Arquivos

```
show-espiritismo/
│
├── index.html          # Arquivo principal do jogo
├── questions.json      # Banco de perguntas do Livro dos Espíritos
├── manifest.json       # Manifesto PWA
├── sw.js              # Service Worker para funcionar offline
├── README.md          # Este arquivo
└── MELHORIAS.md       # Documento com sugestões de melhorias futuras
```

---

## 🎯 Como Jogar

1. **Escolha a dificuldade**:
   - 🟢 **Fácil**: 10 perguntas, 500 pontos cada
   - 🟡 **Normal**: 15 perguntas, 1000 pontos cada
   - 🔴 **Difícil**: 20 perguntas, 2000 pontos cada

2. **Selecione um capítulo** (ou jogue com todos misturados)

3. **Responda as perguntas**:
   - Clique na alternativa correta
   - Ganhe pontos por cada acerto
   - O jogo termina no primeiro erro

4. **Compartilhe seu resultado** no WhatsApp com seus amigos!

---

## 🛠️ Tecnologias Utilizadas

- **React 18** - Framework JavaScript
- **Tailwind CSS** - Estilização via CDN
- **Babel Standalone** - Transpilação JSX no navegador
- **Service Worker API** - Funcionalidade offline
- **Web Share API** - Compartilhamento nativo
- **LocalStorage API** - Persistência de dados

---

## 📱 Instalação como App (PWA)

### No Android (Chrome/Edge)
1. Abra o jogo no navegador
2. Toque no menu (⋮) > "Adicionar à tela inicial"
3. Confirme a instalação
4. Use como um app normal!

### No iPhone/iPad (Safari)
1. Abra o jogo no Safari
2. Toque no botão "Compartilhar" (□↑)
3. Role e toque em "Adicionar à Tela de Início"
4. Confirme
5. Use como um app normal!

### No Desktop (Chrome/Edge)
1. Abra o jogo no navegador
2. Clique no ícone de instalação (+) na barra de endereços
3. Ou vá em Menu > "Instalar Show do Espiritismo"
4. Confirme a instalação

---

## 🎵 Fontes de Áudio

Os sons utilizados são de **domínio público** ou com **licença Creative Commons**:

- Música ambiente: Meditação zen (Pixabay)
- Taça tibetana: Sino tibetano suave (Pixabay)
- Sino grave: Sino de erro zen (Pixabay)
- Transição: Som suave de transição (Pixabay)
- Vitória: Sinos celestiais (Pixabay)

---

## 📚 Sobre o Conteúdo

As perguntas são baseadas em **"O Livro dos Espíritos"** de Allan Kardec, obra fundamental da Doutrina Espírita, publicada em 18 de abril de 1857.

### Capítulos Disponíveis
- Capítulo I - Deus
- Capítulo II - Dos Espíritos
- Capítulo III - Das Leis Morais
- Capítulo IV - Das Esperanças e Consolações

*E muitos outros conforme expandirmos o banco de perguntas!*

---

## 🤝 Como Contribuir

### Adicionar Novas Perguntas
Edite o arquivo `questions.json` seguindo o formato:

```json
{
  "id": 1,
  "book": 0,
  "chapter": "Nome do Capítulo",
  "question": "Texto da pergunta?",
  "options": [
    "Resposta correta",
    "Opção 2",
    "Opção 3",
    "Opção 4"
  ],
  "correct": 0,
  "reference": "Questão X"
}
```

**Dicas**:
- A opção `correct` é o índice (começando em 0) da resposta correta
- Sempre coloque 4 opções
- Use referências do livro original quando possível

### Reportar Bugs
Se encontrar algum problema:
1. Verifique se já não foi reportado
2. Descreva o problema detalhadamente
3. Informe: navegador, sistema operacional, passos para reproduzir

### Sugerir Melhorias
Veja o arquivo `MELHORIAS.md` para ideias futuras ou sugira as suas!

---

## 📝 Roadmap

### Versão 2.1 (Próximo)
- [ ] Sistema de ajudas (pular pergunta, eliminar alternativas)
- [ ] Modo estudo com todas as perguntas
- [ ] Explicações das respostas
- [ ] Mais sons zen

### Versão 2.2
- [ ] Conquistas e badges
- [ ] Modo contra o tempo
- [ ] Temas visuais alternativos

### Versão 3.0
- [ ] Multiplayer local
- [ ] Ranking global
- [ ] Mais livros espíritas

---

## 📞 Compartilhar no WhatsApp

### Texto Sugerido
```
🌟 *Show do Espiritismo* 📖

Jogo de perguntas e respostas sobre O Livro dos Espíritos!

✨ Interface linda e moderna
🎯 Vários níveis de dificuldade  
📚 Perguntas por capítulo
🔊 Sons zen relaxantes
📱 Funciona offline
💯 Totalmente gratuito

Teste seus conhecimentos espíritas agora:
[Cole o link aqui]

#Espiritismo #AllanKardec #EstudoEspírita
```

### Dicas para Viralizar
1. Compartilhe em grupos de estudo espírita
2. Poste nos stories do Instagram/Facebook
3. Grave um vídeo curto jogando (TikTok/Reels)
4. Mencione centros espíritas da sua região
5. Use hashtags relacionadas ao espiritismo

---

## 🙏 Agradecimentos

- **Allan Kardec** - pela obra magnífica
- **Comunidade Espírita** - pelo apoio e divulgação
- **Pixabay** - pelos sons zen gratuitos
- **Você** - por jogar e compartilhar! 💜

---

## 📄 Licença

Este projeto é de código aberto e gratuito para uso educacional.

**Importante**: O conteúdo das perguntas (O Livro dos Espíritos) é de domínio público.

---

## 🌟 Apoie o Projeto

Se este projeto te ajudou nos estudos espíritas:

1. ⭐ Dê uma estrela no repositório (se estiver no GitHub)
2. 📤 Compartilhe com amigos e grupos de estudo
3. 💬 Deixe seu feedback e sugestões
4. 🙏 Ore pelos desenvolvedores

---

## 📧 Contato

Para dúvidas, sugestões ou parcerias:
- Email: [seu-email@exemplo.com]
- WhatsApp: [seu-whatsapp]
- Instagram: [@seu-instagram]

---

**Desenvolvido com 💜 para a comunidade espírita**

*"Nascer, morrer, renascer ainda e progredir sempre, tal é a lei."* - Allan Kardec

---

### Versão: 2.0
### Última atualização: Janeiro 2026
