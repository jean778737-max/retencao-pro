# Radar da Retenção — V1.5

Aplicativo web estático, em português, para qualquer concurso. Começa vazio, sem registros de demonstração. Não precisa de servidor de dados, API, conta ou mensalidade do aplicativo.

## Atualizar da V1.0 à V1.4
1. Na versão antiga, abra Ajustes e exporte um backup JSON completo antes de atualizar. Guarde-o fora do navegador.
2. No mesmo repositório e endereço, substitua todos os arquivos pelos desta versão. Preserve o endereço.
3. Abra novamente com internet e confira a indicação V1.5 em Ajustes. Se necessário, feche e reabra a página após o deploy.
4. A V1.3 aceita backups V1.0, V1.1 e V1.2 e usa o mesmo IndexedDB. Para a V1.0, a data antiga de cada tópico vira a primeira data do cronograma. Datas extras, anotações, imagens, histórico e cronogramas existentes são preservados. A V1.3 mantém o mesmo esquema de dados da V1.2. Guarde sempre o backup antigo.

## Publicação gratuita no GitHub Pages
1. Extraia o ZIP. Crie um repositório novo no GitHub (por exemplo, `radar-retencao`).
2. Envie **todos os arquivos da pasta extraída diretamente à raiz** do repositório. Não envie apenas o ZIP. O `index.html` precisa ficar na raiz. Faça Commit changes.
3. Abra Settings > Pages > Build and deployment. Em Source, escolha Deploy from a branch. Selecione `main` e `/ (root)`; clique Save.
4. Abra o endereço que o GitHub Pages disponibilizar nessa tela. No iPhone/iPad, abra no Safari e use Compartilhar > Adicionar à Tela de Início. A primeira abertura precisa de internet.

## Alternativa: Render Static Site
Envie os arquivos extraídos para a raiz de um repositório; conecte-o a um Static Site, branch main, Publish Directory `.` e Build Command `echo Pronto`. Nenhuma variável de ambiente.

## Uso diário
- Crie o concurso. No Edital, cadastre grupos, matérias, tópicos e subtópicos ou cole um item por linha. A importação de texto/TXT sugere a hierarquia, mas você deve conferir nível e tipo na prévia. Para PDF, copie o texto e organize em linhas antes de colar; não há leitura direta de PDF na V1.
- Abra um tópico, marque como estudado e selecione vários intervalos ou datas. Pode adicionar dias personalizados ou datas pelo calendário, remover datas e reprogramar sem perder o histórico. Os intervalos são contados a partir do dia em que são adicionados. Cada tópico tem seu cronograma e tempo estimado.
- No mesmo tópico, adicione questão: link, ERRO, LEMBRAR, texto e/ou prints. Só precisa preencher o que quiser (ao menos um conteúdo). É possível colar vários links de uma vez. O Caderno é um espelho dos mesmos registros do edital.
- A questão abre em tela própria com link original, texto/prints e anotações. O Qconcursos é acessado pelo link, em outra aba; não se importa automaticamente seu conteúdo ou resultados.
- Na consulta normal, LEMBRAR aparece aberto. Na revisão do tópico ou extra, fica oculto por padrão. Alterne entre Leitura rápida e Revisão ativa. Evite prints que já mostrem o gabarito ao revisar.
- Em Hoje ou no tópico, abra **Iniciar revisão**. Escolha todas as questões, erradas, com dúvida, erros e dúvidas, não revisadas ou acertos seguros. A fila inclui questões de subitens. Erros e dúvidas aparecem primeiro, conforme o último resultado registrado. A seleção é fixa durante a sessão.
- Na revisão contínua, escolha o resultado para salvar e avançar. A sessão fica salva no dispositivo e pode ser retomada pelo tópico ou pela tela Hoje. Você pode manter uma sessão em andamento por concurso. Iniciar outra exige confirmação; resultados já registrados permanecem. Encerrar sem concluir mantém o cronograma pendente.
- Ao terminar as questões, conclua explicitamente o tópico e registre a recuperação do conteúdo. Caso ainda haja questões selecionadas sem resultado, confirme a conclusão parcial. Datas vencidas (incluindo atrasadas) são concluídas juntas; datas futuras permanecem. Revisar antes do prazo não remove datas futuras. Uma sessão filtrada não significa revisão de todas as questões.
- A evolução do tópico apresenta as últimas dez sessões concluídas, com quantidades e percentual de acertos seguros entre as questões registradas. Os filtros e tamanhos podem variar; isso não representa domínio ou retenção garantida.
- Em Questões novas, salve um link para um filtro, caderno ou seleção no Qconcursos, por tópico. O link é aberto externamente; não há importação automática nem verificação de que a questão é inédita.
- Cada questão nova acompanha o tópico, sem data individual. Para reforçar uma questão difícil, abra **Revisão extra** e escolha uma data, intervalo ou Auto. Ao registrar resultado, uma extra vencida é concluída; a extra futura permanece. É possível remover extras. O modo Auto opcional usa a última avaliação e a etapa do motor para sugerir uma data.
- Em Ajustes, edite os intervalos rápidos de tópicos e extras (números inteiros, 1–3650 dias, até 30 valores crescentes). Alterações afetam novos agendamentos, não datas salvas. O motor automático das extras usa regras heurísticas e não garante retenção ou aprovação.
- Em Ajustes, configure minutos da meta diária, tempo estimado por tópico e questão e modo de leitura. O timer é de sessão e não é persistido após fechar/recarregar.

## Proteção dos dados
- O armazenamento usa IndexedDB do navegador; não existe sincronização entre dispositivos, navegadores ou endereços de hospedagem. Evite usar o mesmo app simultaneamente em várias abas. Se trocar de domínio, exporte o backup no endereço antigo e importe no novo.
- Faça **Exportar backup completo** regularmente (JSON inclui editais, questões, imagens, revisões, sessões, lixeira e configurações). A tela Hoje lembra quando não há registro de exportação ou quando a última ocorreu há sete dias ou mais. A data indica início da exportação, não confirmação de que o arquivo foi salvo. Guarde fora do navegador. Restaurar substitui todos os dados atuais após confirmação e validação. Excluir dados do navegador, usar navegação privada ou limpeza do sistema pode apagar os registros locais.
- A lixeira de Ajustes recupera questões, tópicos com subitens e concursos, incluindo imagens e históricos. Se o pai original foi excluído, restaure-o primeiro. Sessões interrompidas por exclusão de um concurso ou de seu tópico principal não são recuperadas. Links de materiais removidos individualmente não entram na lixeira. A exclusão definitiva exige confirmação. A lixeira ocupa espaço local e entra no backup.
- Prints: até 8 por questão, até 15 MB por arquivo antes de compressão. Redimensionamento para até 2000 px e JPEG; confira a legibilidade. Prefira PNG/JPEG de questões recortadas. Há limites de espaço do dispositivo.
- PWA: cache dos arquivos do app via service worker em HTTPS/localhost. A instalação e uso offline dependem do suporte do navegador e de abertura inicial online. Links externos necessitam de internet. Sem notificações push.

## Verificações V1.2
Sintaxe JavaScript conferida e testes de lógica em Node com DOM/gravação simulados: migração de V1.0 e V1.1, filtros e prioridade, avanço contínuo, registro individual, preservação de datas futuras, evolução, recuperação de questão/tópico/concurso e validação de links e backups. A navegação do Chromium foi bloqueada pelo ambiente (ERR_BLOCKED_BY_ADMINISTRATOR). Interface, IndexedDB real, cache offline e comportamento do Safari/iOS ainda exigem validação no dispositivo. Faça um cadastro de teste e exporte/restaure um backup antes de registrar dados importantes.

## Novidades V1.3
- Hoje > Calendário: navegue entre meses, toque em um dia e veja os tópicos estudados com datas programadas e as extras individuais daquele dia. As datas vencidas continuam pendentes em Hoje; o calendário mostra as datas originais, não as desloca. Mostra minutos estimados e destaca dias acima da meta de revisão. Uma extra vinculada a um tópico agendado no mesmo dia não adiciona tempo à estimativa, conforme a convenção de Hoje. Para editar uma data, abra o tópico ou a questão.
- Hoje > Radar de dificuldades: reúne os resultados registrados das questões por tópico direto, sem contar o mesmo histórico nos tópicos-pai. Ordena pela quantidade de questões cujo último resultado foi erro ou dúvida, depois pelas questões com dois ou mais erros registrados. Apresenta erros/tentativas, dúvidas e recorrências. Não mede domínio, não prevê aprovação e não reprograma automaticamente os estudos.
- Caderno ou tópico > Revisão rápida do LEMBRAR: percorre as questões que têm uma anotação LEMBRAR, com o ERRO visível e a resposta oculta inicialmente. No tópico inclui seus subitens; no Caderno inclui o concurso ativo. Questões com último resultado de erro/dúvida aparecem primeiro. É uma consulta ativa sem registro de resultado, não conclui revisões formais e não muda cronogramas. A posição desta consulta não é salva ao sair; a revisão contínua formal da V1.2 permanece independente e retomável.
- Nenhuma alteração no esquema IndexedDB/JSON. As três ferramentas calculam seus dados a partir dos registros já existentes.

## Verificações V1.3
Sintaxe de app.js e sw.js conferida. Testes de lógica em Node com DOM e gravação simulados: regressão dos testes V1.2; calendário mensal (incluindo fevereiro bissexto), datas atrasadas e futuras, estimativas sem dupla contagem de extras, meta diária; radar por tópico direto, recorrência; revisão rápida geral e por tópico, ocultar/revelar, avanço, retorno e ausência de alterações nos dados. Ainda é necessário validar armazenamento real, atualização do PWA e experiência completa no Safari/iOS.

## V1.4 — Painel geral

Na aba Hoje, o resumo de monitoramento permite abrir o painel detalhado do concurso selecionado. Nenhum cadastro adicional e nenhuma mudança de schema ou cronogramas. A cobertura considera tópicos finais (sem filhos), como no edital. Datas de hoje, atrasadas e futuras são agendamentos, não questões únicas. Revisões concluídas contam registros de revisão de tópicos, sem confundir com várias datas baixadas juntas. Desempenho dos últimos 30 dias contabiliza resultados individuais de questões, incluindo repetições. Matérias usam o ancestral do tipo matéria mais próximo, e itens sem matéria ficam em grupo separado. Prioridades mostram atrasos e dificuldades, não probabilidade de aprovação. O tempo pendente é estimado e o cronômetro geral mostra a sessão atual, sem separar concursos; não existe medição histórica de tempo nas versões anteriores, nem é criada uma estimativa fictícia. Exporte backup antes de atualizar.

## V1.5 — acabamento visual
Painel com seis cartões, cobertura, monitoramento por matéria, gráfico circular de desempenho e prioridades. Ajustes visuais nas demais telas. Motor, esquema de dados, regras de agendamento e IndexedDB preservados. Os indicadores continuam usando os registros reais; sem histórico permanente de tempo.

## V1.6 — painel fiel ao protótipo
Cartão único, seis indicadores em duas colunas, cobertura, matérias, gráfico circular e prioridades na sequência original. Informações complementares ficam em Mais detalhes. Motor e armazenamento preservados, sem migração de esquema.

## V1.7 — fundo branco e estilo neutro do chat
Fundo branco em toda a interface, inclusive cabeçalho e navegação, paleta neutra, cartões e separadores sem sombras, painel com a sequência e as legendas do protótipo. Detalhes adicionais fora do cartão principal. Sem mudanças no motor, armazenamento, esquema de backup ou regras de agendamento. A aparência é uma reprodução do protótipo claro, não uma captura pixel a pixel do aplicativo ChatGPT.

## V1.8 — referência visual escura
Fundo preto e painel #1b1b1b, bordas #414141, texto claro, proporções e cores das capturas enviadas. Informações auxiliares mantidas em Mais detalhes. Nenhuma mudança de esquema de dados, motor de revisão ou agendamentos.
