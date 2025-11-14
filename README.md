# 🌍 AFROLUME - Loja de Moda Africana

Bem-vindo ao site da **Afrolume**! Uma loja online moderna e animativa especializada em roupas africanas para o público jovem.

![Status](https://img.shields.io/badge/Status-Completo-success)
![Versão](https://img.shields.io/badge/Versão-1.0.0-blue)

---

## 🎯 Sobre o Projeto

A **Afrolume** é uma loja virtual que celebra a cultura africana através da moda. O site oferece uma experiência de compra completa e moderna, com design chamativo, animações suaves e cores que remetem aos tons de pele africanos.

### ✨ Características Principais

- 🎨 **Design Moderno e Animativo**: Interface com animações suaves e transições elegantes
- 🛍️ **Sistema de Carrinho Completo**: Adicione, remova e gerencie seus produtos
- 🔐 **Login Obrigatório**: Sistema de autenticação simples com armazenamento local
- 💳 **Múltiplas Formas de Pagamento**: PIX (QR Code), Boleto (código de barras), Cartão, Cupom e Senha Secreta
- 📧 **Notificações por Email**: Confirmações automáticas de pedidos
- 📊 **Histórico de Compras**: Acompanhe todas as suas compras anteriores
- 📱 **Responsivo**: Funciona perfeitamente em desktop e mobile
- 🎨 **Paleta de Cores Africanas**: Tons de pele, bege, marrom claro e terracota

---

## 🚀 Funcionalidades Implementadas

### ✅ Concluído

1. **Sistema de Login/Logout**
   - Login com nome e senha
   - Armazenamento persistente no navegador (localStorage)
   - Exibição do nome do usuário logado
   - Botão de logout funcional

2. **Catálogo de Produtos**
   - Card animado da blusa africana
   - Imagem de alta qualidade
   - Descrição detalhada
   - Preço em destaque
   - Botão "Adicionar ao Carrinho"

3. **Sistema de Carrinho**
   - Ícone com contador de itens
   - Modal do carrinho com lista de produtos
   - Botão para remover itens
   - Cálculo automático do total
   - Persistência no localStorage

4. **Checkout Completo**
   - **Passo 1**: Coleta de email do cliente
   - **Passo 2**: Escolha da forma de pagamento
   - **Passo 3**: Detalhes do pagamento
   - **Passo 4**: Confirmação e informações de retirada

5. **Formas de Pagamento**
   - **PIX**: Gera QR Code real usando QRCode.js
   - **Boleto**: Gera código de barras usando JsBarcode
   - **Cartão**: Formulário completo (número, nome, validade, CVV)
   - **Cupom**: Campo para inserir código do cupom
   - **Senha Secreta**: Campo para senha "AFRROLUME"

6. **Sistema de Confirmação**
   - Confirmação automática após 10 segundos
   - Mensagem de sucesso com animação
   - Informação do local de retirada: "No prédio onde localiza a Ralkin"
   - Email de confirmação (configurável)

7. **Histórico de Compras**
   - Lista todas as compras do usuário
   - Informações: data, produtos, valor, status
   - Armazenamento permanente no navegador

8. **Redes Sociais**
   - Links para Instagram, TikTok e Email no rodapé
   - Ícones animados e clicáveis
   - Efeito hover com elevação

9. **Sistema de Notificações**
   - Notificações animadas para ações do usuário
   - Tipos: sucesso, erro, aviso, informação
   - Aparecem no canto superior direito

---

## 📧 CONFIGURAÇÃO DO EMAIL (IMPORTANTE!)

O site está preparado para enviar emails automáticos usando **EmailJS**. Siga este tutorial completo para configurar:

### 🔧 Passo a Passo - Configuração do EmailJS

#### 1️⃣ Criar Conta no EmailJS

1. Acesse: [https://www.emailjs.com/](https://www.emailjs.com/)
2. Clique em **"Sign Up"** (Cadastrar)
3. Crie sua conta gratuita (permite 200 emails/mês grátis)
4. Confirme seu email

#### 2️⃣ Adicionar Serviço de Email

1. Após login, vá para **"Email Services"**
2. Clique em **"Add New Service"**
3. Escolha seu provedor de email:
   - **Gmail** (recomendado para iniciantes)
   - Outlook
   - Yahoo
   - Ou outro de sua preferência
4. Conecte sua conta de email
5. **Anote o Service ID** (ex: `service_xyz123`)

#### 3️⃣ Criar Template de Email

1. Vá para **"Email Templates"**
2. Clique em **"Create New Template"**
3. Configure o template:

**Template para Início de Compra:**
```
Subject: 🛍️ Iniciando Compra - Afrolume

Olá {{to_name}},

Você está iniciando uma compra na Afrolume!

📦 Produtos: {{products}}
💰 Total: R$ {{total}}

Finalize seu pagamento para confirmar o pedido.

Obrigado,
Equipe Afrolume
```

**Template para Confirmação:**
```
Subject: ✅ Pedido Confirmado #{{order_id}} - Afrolume

Olá {{to_name}},

Seu pedido foi confirmado com sucesso! 🎉

📦 Produtos: {{products}}
💰 Total: R$ {{total}}

📍 Local de Retirada:
{{pickup_location}}

Obrigado por comprar na Afrolume!

Equipe Afrolume
```

4. **Anote o Template ID** (ex: `template_abc456`)

#### 4️⃣ Obter Public Key

1. Vá para **"Account"** → **"General"**
2. Procure por **"Public Key"**
3. **Anote a Public Key** (ex: `user_xyz789abc`)

#### 5️⃣ Configurar no Código

Abra o arquivo `js/app.js` e encontre esta seção no início:

```javascript
// ========== CONFIGURAÇÃO DO EMAILJS ==========
const EMAIL_CONFIG = {
    serviceID: 'SEU_SERVICE_ID',      // ← Cole seu Service ID aqui
    templateID: 'SEU_TEMPLATE_ID',    // ← Cole seu Template ID aqui
    publicKey: 'SUA_PUBLIC_KEY'       // ← Cole sua Public Key aqui
};
```

**Substitua** os valores pelos seus:

```javascript
const EMAIL_CONFIG = {
    serviceID: 'service_xyz123',      // Seu Service ID real
    templateID: 'template_abc456',    // Seu Template ID real
    publicKey: 'user_xyz789abc'       // Sua Public Key real
};
```

#### 6️⃣ Testar o Sistema

1. Abra o site no navegador
2. Faça login
3. Adicione um produto ao carrinho
4. Finalize a compra
5. Digite seu email REAL
6. Escolha qualquer forma de pagamento
7. Aguarde 10 segundos
8. Verifique seu email! 📧

---

### 📧 Alternativas ao EmailJS

Se preferir outras soluções:

#### **Opção 1: FormSubmit (Mais Simples)**

1. Acesse: [https://formsubmit.co/](https://formsubmit.co/)
2. Não precisa cadastro!
3. Modifique a função `sendEmail()` no `js/app.js`:

```javascript
function sendEmail(type, data) {
    fetch('https://formsubmit.co/SEU_EMAIL@gmail.com', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        },
        body: JSON.stringify({
            name: data.customer_name,
            email: data.customer_email,
            message: `Pedido: ${data.products} - Total: R$ ${data.total}`
        })
    });
}
```

#### **Opção 2: Gmail SMTP (Mais Avançado)**

Para usar SMTP do Gmail, você precisará de um servidor backend (Node.js, PHP, Python, etc.), o que **não é possível** em sites estáticos puro HTML/CSS/JS.

#### **Opção 3: Webhook Services**

- **Zapier**: Conecte formulários a email
- **Make (Integromat)**: Automações de email
- **n8n**: Alternativa open-source

---

## 🛠️ Como Usar o Site

### Para Clientes

1. **Acesse o site** no navegador
2. **Faça Login**:
   - Digite seu nome
   - Crie uma senha
   - Clique em "Entrar"
3. **Navegue pelos Produtos**:
   - Veja a blusa Dashiki Tradicional
   - Clique em "Adicionar" para colocar no carrinho
4. **Visualize o Carrinho**:
   - Clique no ícone do carrinho no header
   - Revise seus itens
   - Clique em "Finalizar Compra"
5. **Checkout**:
   - Digite seu email
   - Escolha a forma de pagamento
   - Preencha os dados necessários
   - Aguarde 10 segundos para confirmação
6. **Confirmação**:
   - Veja a mensagem de sucesso
   - Anote o local de retirada
   - Verifique seu email
7. **Histórico**:
   - Clique em "Meu Histórico" no menu
   - Veja todas as suas compras

### Para Desenvolvedores

**Estrutura de Arquivos:**
```
afrolume/
├── index.html          # Página principal
├── css/
│   └── style.css      # Estilos e animações
├── js/
│   └── app.js         # Lógica JavaScript
└── README.md          # Este arquivo
```

**Tecnologias Utilizadas:**
- HTML5
- CSS3 (Animações, Grid, Flexbox)
- JavaScript Vanilla (ES6+)
- EmailJS (envio de emails)
- QRCode.js (geração de QR Codes)
- JsBarcode (geração de códigos de barras)
- Font Awesome (ícones)
- Google Fonts (tipografia)

**Armazenamento Local:**
- `afrolume_user`: Dados do usuário logado
- `afrolume_cart`: Itens do carrinho
- `afrolume_history`: Histórico de compras

---

## 🎨 Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| Primary | `#C4956C` | Botões, destaques |
| Secondary | `#D4A574` | Gradientes |
| Tertiary | `#E8C8A0` | Backgrounds |
| Dark | `#8B6F47` | Textos escuros |
| Accent | `#F5DEB3` | Detalhes |
| Background | `#FFF8F0` | Fundo geral |

---

## 📱 Responsividade

O site é totalmente responsivo e se adapta a:
- 📱 Smartphones (320px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)
- 🖥️ Telas grandes (1440px+)

---

## 🔐 Segurança e Privacidade

**Importante:**
- Os dados são armazenados **apenas no navegador** do usuário (localStorage)
- **Não há servidor backend** - site 100% estático
- As senhas são armazenadas em texto simples no navegador (não use senhas reais!)
- Para produção, recomenda-se implementar autenticação real com backend

---

## 🚀 Como Publicar o Site

### Opção 1: GitHub Pages (Gratuito)

1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Vá em Settings → Pages
4. Escolha a branch `main`
5. Seu site estará em: `https://seuusuario.github.io/afrolume`

### Opção 2: Netlify (Gratuito)

1. Acesse [netlify.com](https://netlify.com)
2. Arraste a pasta do projeto
3. Pronto! Site no ar

### Opção 3: Vercel (Gratuito)

1. Acesse [vercel.com](https://vercel.com)
2. Importe o projeto
3. Deploy automático

---

## 🐛 Solução de Problemas

### Email não está sendo enviado?

1. Verifique se configurou as credenciais do EmailJS
2. Abra o Console do navegador (F12)
3. Procure por mensagens de erro
4. Verifique se o Service ID, Template ID e Public Key estão corretos

### Carrinho não está salvando?

1. Verifique se o navegador permite localStorage
2. Não use modo anônimo/privado
3. Limpe o cache se necessário

### Site não carrega corretamente?

1. Verifique sua conexão com internet (CDNs)
2. Limpe o cache do navegador
3. Teste em outro navegador

---

## 📄 Licença

Este projeto foi desenvolvido para a **Afrolume** e é de propriedade exclusiva da empresa.

---

## 👥 Contato

- 📧 Email: contato@afrolume.com
- 📱 Instagram: [@afrolume](https://instagram.com/afrolume)
- 🎵 TikTok: [@afrolume](https://tiktok.com/@afrolume)

---

## 🎉 Recursos Futuros (Não Implementados)

Sugestões para próximas versões:

- [ ] Adicionar mais produtos ao catálogo
- [ ] Sistema de busca e filtros
- [ ] Programa de fidelidade
- [ ] Chat ao vivo
- [ ] Rastreamento de pedidos
- [ ] Sistema de avaliações
- [ ] Wishlist (lista de desejos)
- [ ] Integração com gateway de pagamento real
- [ ] Painel administrativo
- [ ] Sistema de cupons de desconto funcional

---

## 📸 Screenshots

### Página Inicial
- Hero section com call-to-action
- Design com cores africanas

### Catálogo de Produtos
- Card animado da blusa
- Botão "Adicionar ao Carrinho"

### Carrinho
- Lista de produtos
- Cálculo de total
- Botão finalizar compra

### Checkout
- Coleta de email
- Múltiplas formas de pagamento
- Confirmação com animação

### Histórico
- Lista de todas as compras
- Detalhes de cada pedido

---

## 🙏 Agradecimentos

Obrigado por escolher a **Afrolume**! Vista-se com a essência da África! 🌍✨

---

**Desenvolvido com 💛 para a comunidade afro**

*Última atualização: 2024*
