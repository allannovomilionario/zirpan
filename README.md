{
  "identificacao": {
    "nome_app": "Conexão Certa",
    "versao": "1.0.0",
    "data_criacao": "2026-05-23",
    "hora_criacao": "13:25:28",
    "codigo_unico": "20260523132528",
    "descricao_curta": "Aplicativo de encontros, conversas e compartilhamento de vídeos para conectar pessoas."
  },
  "objetivo_principal": "Proporcionar um espaço seguro e interativo onde pessoas podem se conhecer, conversar e compartilhar momentos através de vídeos, facilitando conexões reais e relacionamentos.",
  "funcionalidades": {
    "cadastro_e_perfil": {
      "descricao": "Criação de conta com dados básicos, fotos, biografia e preferências de relacionamento.",
      "campos_obrigatorios": ["nome", "idade", "genero", "interesses", "cidade", "foto_perfil"],
      "opcionais": ["profissao", "hobbies", "descricao_pessoal"]
    },
    "sistema_de_correspondencia": {
      "descricao": "Sugestões de perfis com base em localização, interesses e preferências definidas.",
      "acao": "Curtir ou ignorar perfil; quando ambos se curtem, é criada uma conexão"
    },
    "conversas": {
      "descricao": "Chat em tempo real com mensagens de texto, emojis, fotos e áudios.",
      "recursos": ["mensagem_texto", "envio_fotos", "mensagem_voz", "confirmação_leitura", "status_online"]
    },
    "postagem_de_videos": {
      "descricao": "Funcionalidade principal para compartilhar vídeos no perfil ou no feed para outros usuários verem.",
      "regras_e_especificacoes": {
        "duracao_maxima": "30 segundos",
        "tamanho_maximo_mb": "50",
        "formatos_suportados": ["MP4", "MOV"],
        "privacidade": [
          "Público: visível para todos",
          "Apenas conexões: visível só para quem deu match",
          "Privado: apenas eu vejo"
        ],
        "moderacao": "Todos os vídeos passam por análise automática e humana para evitar conteúdo inadequado"
      }
    },
    "feed_de_videos": {
      "descricao": "Página inicial com rolagem vertical, mostrando vídeos de outros usuários que estão na sua região ou possuem interesses em comum.",
      "acoes": ["curtir_video", "comentar_video", "compartilhar_perfil", "enviar_mensagem"]
    }
  },
  "regras_e_seguranca": {
    "politica_de_conteudo": "É proibido conteúdo violento, explícito, discriminatório, ilegal ou que viole direitos de terceiros.",
    "denuncias": "Sistema para denunciar perfis ou conteúdos inadequados, com análise em até 24h.",
    "bloqueio": "Possibilidade de bloquear usuários indesejados.",
    "verificacao": "Sistema de verificação de perfil por foto para aumentar a segurança e evitar contas falsas."
  },
  "configuracoes_tecnicas": {
    "armazenamento_videos": "Armazenamento em nuvem otimizado para streaming rápido",
    "compressao": "Compressão automática dos vídeos para economizar dados do usuário",
    "compatibilidade": "Android 10+ e iOS 14+",
    "conexao": {
      "url_api": "https://api.conexaocerta.com.br/v1",
      "suporte_offline": "Visualização de mensagens já carregadas"
    }
  },
  "interface_e_design": {
    "paleta_de_cores": {
      "principal": "#E91E63",
      "secundaria": "#FFC107",
      "fundo": "#FFFFFF",
      "texto": "#333333"
    },
    "navegacao": ["Início", "Buscar", "Mensagens", "Perfil"]
  }
}
