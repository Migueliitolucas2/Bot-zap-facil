# Bot-zap-facil// ===== CÓDIGO COMPLETO DO BOT + COMANDOS LIMPOS =====
const makeWASocket = require('@whiskeysockets/baileys').default;
const { useMultiFileAuthState } = require('@whiskeysockets/baileys');
const fs = require('fs').promises;

// Cria pasta para salvar a sessão do bot
async function prepararPastaSessao() {
  try {
    await fs.access('./sessao-bot');
  } catch (erro) {
    await fs.mkdir('./sessao-bot');
    console.log('📂 Pasta de sessão criada!');
  }
}

// Função principal do bot
async function iniciarBot() {
  await prepararPastaSessao();
  const { state, saveCreds } = await useMultiFileAuthState('./sessao-bot');

  // Configura o bot
  const bot = makeWASocket({
    auth: state,
    printQRInTerminal: false // Usa código de par em vez de QR Code
  });

  // Gera o código de par para conectar
  bot.ev.on('connection.update', async (infoConexao) => {
    if (infoConexao.pairingCode) {
      console.log('\n====================================');
      console.log('📟 SEU CÓDIGO DE PAR: ' + infoConexao.pairingCode);
      console.log('====================================');
      console.log('👉 COMO USAR:');
      console.log('1. Abra o WhatsApp no seu celular');
      console.log('2. Vá em Ajustes → Dispositivos conectados');
      console.log('3. Toque em "Conectar um dispositivo"');
      console.log('4. Toque em "Usar código de par" (em baixo da tela)');
      console.log('5. Digite o código acima!\n');
    }

    // Mensagem quando conectar
    if (infoConexao.connection === 'open') {
      console.log('✅ BOT CONECTADO COM SUCESSO!');
      console.log('💬 Envie !ajuda no WhatsApp para ver os comandos!\n');
    }
  });

  // Salva a sessão para não precisar digitar o código toda hora
  bot.ev.on('creds.update', saveCreds);

  // ===== PARTE DOS COMANDOS (AQUI É ONDE VOCÊ EDITA!) =====
  bot.ev.on('messages.upsert', async (msgRecebida) => {
    const mensagem = msgRecebida.messages[0];
    
    // Ignora mensagens que o próprio bot enviou ou que não têm texto
    if (!mensagem.message || mensagem.key.fromMe) return;

    // Pega informações importantes da mensagem
    const textoDaMensagem = mensagem.message.conversation || '';
    const idDoChat = mensagem.key.remoteJid;
    const ehGrupo = idDoChat.includes('@g.us');


    // 🔹 COMANDO 1: !oi
    if (textoDaMensagem.toLowerCase() === '!oi') {
      await bot.sendMessage(idDoChat, { text: 'Oi oi! Tudo bem?! 🤗' });
    }


    // 🔹 COMANDO 2: !hora
    if (textoDaMensagem.toLowerCase() === '!hora') {
      const horaAtual = new Date().toLocaleTimeString('pt-BR', { timeZone: 'America/Sao_Paulo' });
      await bot.sendMessage(idDoChat, { text: `🕒 Hora em São Paulo: ${horaAtual}` });
    }


    // 🔹 COMANDO 3: !sorteio
    if (textoDaMensagem.toLowerCase().startsWith('!sorteio')) {
      // Pega o prêmio que o usuário escreveu (ex: !sorteio Chocolate → prêmio = Chocolate)
      const premioDoSorteio = textoDaMensagem.split(' ').slice(1).join(' ') || 'presente surpresa';
      await bot.sendMessage(idDoChat, { text: `🎉 SORTEIO ABERTO! 🎉\nPrêmio: ${premioDoSorteio}\nEnvie 🎯 no chat para participar!` });
    }


    // 🔹 COMANDO 4: !ban (apenas para grupos)
    if (textoDaMensagem.toLowerCase().startsWith('!ban')) {
      // Verifica se é um grupo
      if (!ehGrupo) {
        await bot.sendMessage(idDoChat, { text: '❌ Esse comando só funciona em grupos!' });
        return; // Para o comando aqui se não for grupo
      }

      // Pega o usuário e o motivo do banimento
      const partesDaMensagem = textoDaMensagem.split(' ');
      const usuarioParaBanir = partesDaMensagem[1]?.replace('@', '') + '@s.whatsapp.net';
      const motivoDoBanimento = partesDaMensagem.slice(2).join(' ') || 'Sem motivo informado';

      // Verifica se o usuário foi mencionado
      if (!usuarioParaBanir) {
        await bot.sendMessage(idDoChat, { text: '⚠️ Como usar: !ban @nome_do_usuario [motivo]' });
        return;
      }

      // Bane o usuário e avisa no grupo
      await bot.groupParticipantsUpdate(idDoChat, [usuarioParaBanir], 'remove');
      await bot.sendMessage(idDoChat, { text: `✅ Usuário banido com sucesso!\nMotivo: ${motivoDoBanimento}` });
    }


    // 🔹 COMANDO 5: !ajuda
    if (textoDaMensagem.toLowerCase() === '!ajuda') {
      await bot.sendMessage(idDoChat, { text: `🤖 BOT ZAP - LISTA DE COMANDOS:\n\n!oi → Eu respondo com uma saudação\n!hora → Vejo a hora atual em São Paulo\n!sorteio [prêmio] → Crio um sorteio no grupo\n!ban @usuario [motivo] → Bano um usuário do grupo (apenas admins)\n\nEnvie qualquer comando para testar! 😊` });
    }

  });
}

// ===== INSTALA AS DEPENDÊNCIAS E INICIA O BOT =====
console.log('🔧 Instalando as bibliotecas necessárias... Aguarde uns segundos!');
const { execSync } = require('child_process');
execSync('npm install @whiskeysockets/baileys @hapi/boom', { stdio: 'inherit' });

// Inicia o bot
iniciarBot();
