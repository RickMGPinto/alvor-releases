---
title: "Política de privacidade do Alvor"
---

**Português** · [English](en/) · [Español](es/) · [Français](fr/) · [Deutsch](de/) · [Italiano](it/) · [한국어](ko/) · [日本語](ja/) · [繁體中文](zh-TW/)

# Política de privacidade do Alvor

*Última revisão: 28 de dezembro de 2026.*

O Alvor é uma app de widgets para o ecrã inicial. Mostra a hora, o tempo e os eventos do calendário. Não tem contas nem publicidade, e não usa ferramentas de estatística ou de seguimento.

## O que fica só no teu aparelho

- **Calendário.** Se deres autorização, o Alvor lê os eventos dos próximos dias para os mostrar no widget. Os eventos nunca saem do aparelho.
- **Música a tocar (opcional).** Se deres o acesso às notificações, o Alvor pergunta ao Android que app está a tocar, o nome da música, o artista e a capa, para os mostrar no widget com os controlos. Não lê, não recebe e não guarda as tuas notificações, e nada disto sai do aparelho.
- **Definições dos widgets.** Temas, cores e opções ficam guardados apenas no aparelho. Não são incluídos em cópias de segurança na nuvem. Se quiseres, podes guardar uma cópia num ficheiro, na pasta que escolheres; inclui a localidade escolhida à mão, mas não os eventos nem os calendários.
- **Última posição conhecida.** A posição e o nome da localidade ficam guardados no aparelho. Servem para o widget continuar a mostrar o tempo quando a app está fechada.

## O que é enviado, e para onde

Para mostrar a previsão do tempo, o Alvor envia **coordenadas arredondadas a duas casas decimais** (cerca de 1 km) a estes serviços, mesmo quando a localização é exata:

| Serviço | Para quê | O que recebe |
|---|---|---|
| Open-Meteo (open-meteo.com) | Previsão do tempo; procura da localidade quando a escreves | Coordenadas arredondadas, ou o nome que escreveste |
| MET Norway (api.met.no) | Previsão de reserva, se a Open-Meteo falhar | Coordenadas arredondadas |
| IPMA (api.ipma.pt) | Avisos meteorológicos em Portugal | Nada sobre ti: a lista de avisos é pública e igual para todos |
| AEMET (aemet.es) | Avisos meteorológicos em Espanha, só se o tempo que mostras for de lá | Nada sobre ti: a lista de avisos é pública e igual para todos |
| INMET (apiprevmet3.inmet.gov.br) | Avisos meteorológicos no Brasil, só se o tempo que mostras for de lá | Nada sobre ti: a lista de avisos é pública e igual para todos |
| NWS (api.weather.gov) | Avisos meteorológicos nos Estados Unidos, só se o tempo que mostras for de lá | Coordenadas arredondadas, para responder só com os avisos desse sítio |
| ECCC (api.weather.gc.ca) | Avisos meteorológicos no Canadá, só se o tempo que mostras for de lá | Coordenadas arredondadas, para responder só com os avisos desse sítio |
| DWD (maps.dwd.de) | Avisos meteorológicos na Alemanha, só se o tempo que mostras for de lá | Coordenadas arredondadas, para responder só com os avisos desse sítio |
| GeoSphere Austria (warnungen.zamg.at) | Avisos meteorológicos na Áustria, só se o tempo que mostras for de lá | Coordenadas arredondadas, para responder só com os avisos desse sítio |
| MET Norway (api.met.no) | Avisos meteorológicos na Noruega, só se o tempo que mostras for de lá | Coordenadas arredondadas, para responder só com os avisos desse sítio |
| GitHub (github.com) | Só na versão instalada a partir do GitHub: procurar e transferir atualizações | Nada sobre ti: a lista de versões é pública e igual para todos |

- **Localização exata ou aproximada.** O Alvor pede a localização e o Android deixa-te escolher entre exata e aproximada. A exata serve para acertar o nome da tua localidade: com a aproximada, o Android desloca a posição até 2 ou 3 km. Para a previsão, as coordenadas são sempre arredondadas como acima. O Alvor usa sobretudo a posição que o telemóvel já tem. Se for preciso uma mais recente, pede-a ao Android, que pode ligar o GPS durante alguns segundos; nunca o mantém ligado. Se preferires, podes escolher uma localidade à mão e a app deixa de usar a localização do aparelho.
- **Nome da localidade.** Para mostrar o nome da tua localidade, o Alvor usa o serviço de geocodificação do próprio Android, que pode ser fornecido pela Google e recebe a posição tal como o Android a deu. Também podes fixar o nome que aparece no widget.
- **O que estes serviços veem.** Como em qualquer ligação à internet, veem o endereço IP do aparelho. O Alvor não lhes envia nenhum identificador teu nem do aparelho.

## O que não fazemos

- Não vendemos nem partilhamos dados com terceiros para publicidade.
- Não criamos perfis nem guardamos histórico de localizações em servidores.
- Não temos servidores próprios: não há nada guardado do nosso lado.

## Autorizações

| Autorização | Para quê | Se recusares |
|---|---|---|
| Localização (exata ou aproximada, à tua escolha) | Mostrar o tempo onde estás e o nome certo da localidade | Escolhes a localidade à mão |
| Calendário | Mostrar os teus eventos no widget | O widget mostra só a hora e o tempo |
| Acesso às notificações (opcional) | Leitor de música: o Android só diz o que está a tocar às apps com este acesso. O Alvor pede ao Android que não lhe entregue notificação nenhuma | O widget não mostra o leitor |
| Alarmes exatos | Acertar o relógio do widget ao minuto | O relógio pode atrasar-se um pouco |
| Internet | Obter a previsão | A previsão não aparece |

## Apagar os dados

Ao desinstalar a app, tudo o que ela guardou no aparelho é apagado. Também podes apagar os dados em Definições › Apps › Alvor › Armazenamento.

## Crianças

O Alvor não se destina especificamente a crianças e não recolhe dados pessoais de ninguém.

## Alterações e contacto

Se esta política mudar, a nova versão é publicada nesta página, com a data atualizada.

Contacto: rickpintodev@gmail.com
