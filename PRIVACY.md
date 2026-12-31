# Política de Privacidade
## Caiws OS — Versão 1.0
### Caiws Solution — Novembro de 2026

Esta Política de Privacidade descreve como o Caiws OS trata os dados do usuário,
em conformidade com a Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº
13.709/2018) e com o Código de Defesa do Consumidor (CDC — Lei nº 8.078/1990).

---

## 1. Dados Coletados

### 1.1 Dados armazenados localmente (no próprio dispositivo)

O Caiws OS armazena localmente apenas as informações necessárias para o seu
funcionamento:

| Dado | Finalidade | Retenção |
|------|-----------|----------|
| Nome de usuário | Identificação de conta | Enquanto a conta existir |
| Hash da senha (SHA-256 + salt) | Autenticação segura | Enquanto a conta existir |
| Arquivos criados pelo usuário | Uso pessoal do usuário | Controlado pelo usuário |
| Logs de sistema (RAM) | Diagnóstico de erros | Apagados ao reiniciar |

**A senha nunca é armazenada em texto claro.** É aplicado hash SHA-256 (FIPS
180-4) com salt aleatório de 16 bytes gerado por hardware.

### 1.2 Dados NÃO coletados

O Caiws OS **não coleta, não transmite e não compartilha**:

- Dados de telemetria ou estatísticas de uso.
- Localização geográfica.
- Histórico de navegação, arquivos ou conteúdo pessoal.
- Identificadores de hardware (MAC, UUID, número de série).
- Qualquer dado com terceiros, anunciantes ou servidores remotos.

A telemetria é **desligada por padrão**. Caso funcionalidades opcionais de
relatório de erros sejam implementadas em versões futuras, serão sempre opt-in
com consentimento explícito do usuário.

## 2. Base Legal (LGPD)

O tratamento de dados pelo Caiws OS fundamenta-se nas seguintes bases legais
previstas no art. 7º da LGPD:

- **Execução de contrato** (art. 7º, V): os dados de conta são necessários para
  autenticação e operação do sistema.
- **Legítimo interesse** (art. 7º, IX): logs em RAM para diagnóstico de falhas
  do sistema, sem persistência após reinicialização.

## 3. Direitos do Titular

Nos termos dos arts. 18 e 19 da LGPD, Você tem direito a:

- **Confirmação e acesso**: saber quais dados estão armazenados.
- **Correção**: alterar sua senha ou nome de usuário a qualquer momento.
- **Eliminação**: excluir sua conta e todos os dados associados.
- **Portabilidade**: os seus arquivos pertencem a Você e podem ser exportados.
- **Revogação do consentimento**: para qualquer funcionalidade futura opt-in.

Para exercer esses direitos, entre em contato: compactcodebrasil@gmail.com

## 4. Segurança

Medidas técnicas implementadas para proteção dos dados:

- Senhas com hash SHA-256 + salt único por conta.
- Bloqueio de conta após 5 tentativas de acesso incorretas.
- Escrita em dispositivos de bloco restrita ao superusuário (root).
- Sem transmissão de dados por rede sem ação explícita do usuário.

## 5. Crianças e Adolescentes

O Caiws OS não é direcionado a menores de 18 anos. Nos termos do art. 14 da
LGPD, o tratamento de dados de crianças e adolescentes requer consentimento
específico de um dos pais ou responsável legal.

## 6. Alterações a Esta Política

Caiws Solution pode atualizar esta política. Alterações relevantes serão
comunicadas ao usuário na primeira utilização após a atualização.

## 7. Contato e Encarregado (DPO)

Caiws Solution  
Responsável pelo tratamento de dados: Wilton Gonçalves Santana  
E-mail: compactcodebrasil@gmail.com

Para dúvidas, exercício de direitos ou reclamações relacionadas à privacidade,
utilize o e-mail acima. Caiws Solution responderá em até 15 dias úteis.

Você também pode registrar reclamações perante a Autoridade Nacional de Proteção
de Dados (ANPD): www.gov.br/anpd

---

*Última atualização: Novembro de 2026*
