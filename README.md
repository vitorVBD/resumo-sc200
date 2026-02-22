## Mitigar ameaças com Microsoft Defender XDR

### Introdução à proteção contra ameaças do Microsoft Defender XDR

O Microsoft Defender XDR é um conjunto de soluções integrado de proteção, que detectam atividades maliciosas em e-mail, dispositivos endpoint, aplicativos e identidade.

### Casos de uso da resposta do XDR

- Detecção da ameaça: Caso um computador seja infectado com malware, o microsoft defender para endpoint detecta esse ataque, emite um alerta para as operações de segurança e envia detalhes. Desabilita o acesso do usuário enquanto o dispositivo estiver infectado comunicando o Intune que o nível de risco do dispositivo foi alterado. Uma Política de Conformidade do Intune configurada com um nível de severidade de risco MDE é ativada e indica que a conta está em não conformidade com a política da organização. O Acesso Condicional criado no Microsoft Entra ID bloqueia o acesso do usuário aos aplicativos.

- Remediação: Por meio de remediação automatizada, aprovação do analista de segurança da remediação automatizada ou investigação manual da ameaça. O defender XDR também corrige essa ameaça em toda a empresa e a todos os clientes do XDR, adicionando informações de inteligencia sobre essa ameaça

- Compartilhar inteligência e restaurar o acesso: Depois que os dispositivos infectados forem corrigidos, o MDE sinalizará o Intune para alterar o status de risco do dispositivo e o Acesso Condicional da ID do Microsoft Entra, em seguida, permitirá o acesso aos recursos corporativos. O Defender usa os sinais para detectar e corrigir ameaças em email, colaboração do office, Azure e muito mais.

- Acesso Restrito: O usuário afetado fica impedido de acessar recursos corporativos. Isso se aplica a todas as novas solicitações de recursos e bloqueia qualquer acesso atual aos recursos que dão suporte à CAE (avaliação de acesso contínuo). As pessoas são capazes de realizar tarefas gerais de produtividade da Internet, como pesquisa no YouTube, Wikipédia e qualquer outra coisa que não exija autenticação corporativa, mas não terá acesso a recursos corporativos.

- Acesso restaurado: Depois que a ameaça for corrigida e limpa, o MDE disparará o Intune para atualizar a ID do Microsoft Entra e o Acesso Condicional restaurará o acesso do usuário aos recursos corporativos.

