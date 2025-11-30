### Aplicativo SpeedZone

<img width="1287" height="464" alt="Captura de tela 2025-11-29 190635" src="https://github.com/user-attachments/assets/f99f2ec6-36c1-4061-ba30-f4ac37c706cd" />

Este bloco lista as dependências essenciais do projeto. O import dart:convert é usado para a manipulação de dados, especificamente para converter JSON em Map/List e vice-versa, sendo vital para a comunicação de dados. O dart:html permite que o aplicativo acesse o localStorage, possibilitando a leitura e escrita dos dados salvos diretamente no navegador. O flutter/material.dart é a base, permitindo a utilização de todos os widgets do Material Design para construir a interface. Os Outros imports garantem a interligação com as outras telas do aplicativo, como as telas de Homologacao ou Detalhes.

<img width="1264" height="459" alt="Captura de tela 2025-11-29 190656" src="https://github.com/user-attachments/assets/aa2f8e60-ac0a-418d-b888-c0dbe816e86d" />

A propriedade idInicial é um parâmetro de navegação usado para garantir que o aplicativo possa abrir diretamente um projeto específico no carregamento da tela. Se um ID for passado, a lógica da tela o utiliza para focar imediatamente o PageView ou a visualização no projeto correspondente, otimizando o fluxo de trabalho do usuário.

<img width="1264" height="459" alt="Captura de tela 2025-11-29 190656" src="https://github.com/user-attachments/assets/6d83ab65-8157-418a-aee9-5c0391b99c03" />

Esta parte do código define as principais listas e variáveis de controle de estado: _projetos representa a lista final de projetos que aparece na tela ( filtrada para mostrar apenas os de algum status específico). _projetosFiltrados é a lista que é realmente exibida após a aplicação de filtros ou busca do usuário. _todosProjetos é a versão dos dados brutos vindos do localStorage antes de qualquer processamento. _sugestoes guarda os resultados da pesquisa em tempo real, mostrando sugestões de projetos para acesso rápido. As variáveis booleanas incluem _loading, que exibe o estado "carregando" no início da tela, _vazio, que ativa a mensagem "nenhum projeto encontrado", e _loadError, que marcaria um erro, mas não está visível na tela. Por fim, _index é a variável que controla qual projeto está em foco na tela, permitindo a navegação sequencial.

<img width="1150" height="539" alt="Captura de tela 2025-11-29 190727" src="https://github.com/user-attachments/assets/24983714-0885-4265-84ed-7862e1b53e64" />

A função ou lógica que determina o cargo do usuário é essencial para adaptar a interface, pois retorna true se o cargo salvo no localStorage for "mecanico". Essa verificação é crucial e usada em todo o aplicativo para exibir ou ocultar opções específicas, botões de ação ou fluxos de trabalho (como envio para homologação) que são exclusivos para o perfil de usuário logado.

<img width="1150" height="539" alt="Captura de tela 2025-11-29 190727" src="https://github.com/user-attachments/assets/3d4156e9-2f5e-49c5-8434-fe09a43784cc" />

Esta lista detalha os componentes de interface e as funções de processamento de dados. A variável decoded é o resultado da conversão de uma string JSON em um Map utilizável pelo Dart, enquanto a variável loaded representa o processo que transforma esse JSON já convertido em objetos Projeto tipados. O TextField é o componente de interface para a digitação na barra de busca, e o ListView.builder é usado tanto para a lista principal de projetos quanto para criar o autocomplete com as sugestões de busca. O PageView é o componente de layout que permite a navegação por páginas (projetos) horizontalmente. Por fim, Container e Cards/Containers são usados para a organização visual e para a exibição individual dos detalhes de cada projeto na tela.

<img width="1017" height="557" alt="Captura de tela 2025-11-29 191420" src="https://github.com/user-attachments/assets/6562b5d5-5484-4e88-9fcf-2c3a48fee391" />

Este bloco de código Dart/Flutter é responsável pela lógica de navegação e redirecionamento de tela baseada no status do projeto. O trecho inicial  usa Navigator.pushReplacement para navegar para a tela AFazer se nenhuma outra condição for satisfeita, o que impede o retorno à tela anterior. Se o status contiver "andamento" , o código tenta localizar a posição (pos) do projeto na lista. Se encontrado, ele atualiza o _index para focar o PageView no projeto; caso contrário, navega para a tela Andamento via pushReplacement. Por fim, se o status for "homologação" , ele navega diretamente para a tela Homologacao, garantindo que o usuário seja direcionado ao fluxo correto do projeto.

<img width="951" height="493" alt="Captura de tela 2025-11-29 191518" src="https://github.com/user-attachments/assets/82d6298f-1ae1-4e5f-b3c7-b406db08d1b3" />

Esta seção do método build da tela define a interface de carregamento inicial. O código verifica a variável de estado _loading : se _loading for true, a tela retorna um Scaffold com backgroundColor: Colors.black e exibe um CircularProgressIndicator (ícone de carregamento) centralizado na cor branca. Isso assegura que o usuário receba um feedback visual imediato enquanto os dados da lista de projetos estão sendo buscados e processados, antes de renderizar o conteúdo principal da aplicação.

<img width="1154" height="355" alt="Captura de tela 2025-11-29 191329" src="https://github.com/user-attachments/assets/ce58d83d-ee7c-4866-b28a-f594a9de5ffe" />

Este trecho trata da inicialização da tela e do foco em um projeto específico caso um ID tenha sido passado durante a navegação (widget.idInicial). O código primeiro sanitiza o ID recebido, criando o idNorm . Em seguida, ele utiliza _projetos.indexWhere  para encontrar a posição (pos) desse projeto na lista. Se o projeto for encontrado (pos != -1), o _index da tela é atualizado via setState() , fazendo com que o PageView comece na página daquele projeto. O bloco final inclui tratamento básico para listas vazias (_vazio = true) ou erros de carregamento (_loadError = true).

<img width="1090" height="525" alt="Captura de tela 2025-11-29 191446" src="https://github.com/user-attachments/assets/a0d4ef87-ca07-4803-92fe-6d3fdbc46226" />

Este bloco de código implementa a lógica de persistência e atualização de dados no localStorage após uma ação de modificação (como marcar um projeto como concluído). O código itera sobre a lista de projetos (carregada do storage) usando um loop for . Dentro do loop, ele verifica se o idProjeto do item atual corresponde ao ID a ser atualizado . Se for encontrado, um novo mapa atualizado é criado, e os atributos do projeto são sobrescritos: o status é definido como "HOMOLOGAÇÃO", e os demais dados são preenchidos com os valores da tela (pTela). O mapa atualizado substitui o item original na lista , e o loop é finalizado com break.

<img width="1189" height="545" alt="Captura de tela 2025-11-29 191408" src="https://github.com/user-attachments/assets/9ee8a9bd-cbd0-4da8-a02f-740f3ee1bf06" />

Este código combina a lógica de busca em tempo real com o tratamento de ações do usuário. O trecho superior  define a variável resultados aplicando um filtro (where) que busca por termos correspondentes no ID do Projeto ou no Modelo. O setState subsequente popula a lista _sugestoes com os 8 primeiros resultados (take(8)), alimentando o autocomplete. A função void _abrirSugestao é disparada ao clicar em uma sugestão, limpando a lista de sugestões. Dentro dela, há uma importante funcionalidade: se o status for "A FAZER" e o usuário não tiver a permissão isMecanico, a ação é bloqueada (return), impedindo a navegação para uma página não permitida.

<img width="1186" height="559" alt="Captura de tela 2025-11-29 191916" src="https://github.com/user-attachments/assets/f083ab70-a68e-4381-9548-ac5cf26d4c31" />

Este bloco define a estrutura de layout visual (Scaffold) para a tela principal (quando _loading é false). A tela é envolvida por um SafeArea e usa um Column para organizar seus filhos verticalmente. São utilizados SizedBox para definir o tamanho da barra de pesquisa (_barraPesquisa()) e adicionar espaçamento entre os elementos. A lógica chave está no if (_sugestoes.isNotEmpty): se houver sugestões, um Container estilizado é exibido, e dentro dele, o ListView.builder é o responsável por construir a lista dinâmica de autocomplete para o usuário.

<img width="1088" height="561" alt="Captura de tela 2025-11-29 191926" src="https://github.com/user-attachments/assets/19d09140-b006-4014-8c16-eb926032e1c9" />

Este código é o construtor de itens (itemBuilder) para o ListView.builder (a lista de sugestões). Para cada item da lista _sugestoes, ele retorna um ListTile formatado. O ListTile exibe os dados de forma organizada: no leading (lado esquerdo), ele tenta carregar a Image.asset do projeto; se a imagem não existir, exibe um ícone genérico como fallback. O title mostra o ID do projeto, e o subtitle exibe o status atual. O onTap está configurado para chamar a função _abrirSugestao(item), que inicia o processo de navegação ou visualização.

<img width="1234" height="576" alt="Captura de tela 2025-11-29 191436" src="https://github.com/user-attachments/assets/eea32d66-2fa3-46d2-9f63-ea74c337ca56" />

Este print contém duas funções utilitárias importantes: void _ajustarIndex() e a função de _marcarComoConcluido (início). O _ajustarIndex()  é uma função de segurança para corrigir o _index do PageView: se a lista filtrada estiver vazia, ele reseta o _index para 0; se o índice atual for maior que o tamanho da lista, ele é ajustado para o último item válido (length - 1). A função _marcarComoConcluido  carrega os dados atuais da tela (pTela) e, em seguida, inicia o processo de carregamento dos dados JSON (raw) do localStorage do navegador para que a lista completa possa ser atualizada antes de ser salva.

<img width="1103" height="576" alt="Captura de tela 2025-11-29 191342" src="https://github.com/user-attachments/assets/2f465956-62e5-4c94-81bc-05e861a36d3e" />

Esta função void _filtrar(String valor)  lida com a lógica de busca rápida por ID e a limpeza do autocomplete. O bloco inicial garante que, se o campo de busca estiver vazio, as sugestões e o índice (_index) sejam resetados via setState(). Se houver um valor, o código tenta convertê-lo em número (int.tryParse). A chave está no _projetos.indexWhere, que busca um projeto cujo ID corresponda ao termo de busca exato. Se um projeto for encontrado (idxLocal != -1), o código limpa as sugestões e define o _index para a posição do projeto encontrado , focando a visualização no item único.

<img width="1181" height="594" alt="Captura de tela 2025-11-29 201248" src="https://github.com/user-attachments/assets/b157326d-7042-4d55-922d-8c00604d3798" />

Este bloco de código define a estrutura visual e a ação de um card de projeto na lista. Ele inicia exibindo a imagem do projeto usando Image.asset  com uma altura fixa e ajuste de preenchimento (BoxFit.cover), seguida pelo Text com o p.modelo do projeto, formatado em cor branca levemente transparente . A parte chave é o ElevatedButton , centralizado e com largura fixa, que, ao ser pressionado (onPressed), executa o Navigator.push para levar o usuário à tela de Detalhes do projeto. O push permite o retorno à tela atual, e a rota passa o idProjeto e o modelo como parâmetros para que a tela de destino saiba qual projeto exibir.

<img width="1101" height="561" alt="Captura de tela 2025-11-29 192009" src="https://github.com/user-attachments/assets/8fec9dcb-f4ca-4882-82df-9bc6e6ed439e" />

Este trecho demonstra a estrutura interna da seção de detalhes de um projeto. O widget Expanded  garante que o conteúdo de detalhes ocupe o espaço restante disponível na tela. Dentro do Expanded, o SingleChildScrollView permite que a lista de informações do projeto possa ser rolada caso o conteúdo exceda o tamanho da tela. Inicialmente, ele exibe o ID do Projeto (p.idProjeto) de forma destacada em negrito (FontWeight.bold) e na cor branca. A seção subsequente, dentro do Padding , é onde as informações técnicas são exibidas, utilizando a função reutilizável _linha(...) para mostrar pares de chave-valor (ex: 'FABRICAÇÃO', 'POTÊNCIA', 'ACELERAÇÃO'), garantindo que os detalhes técnicos do projeto sejam listados de forma organizada.

<img width="1149" height="297" alt="Captura de tela 2025-11-29 201334" src="https://github.com/user-attachments/assets/ec394534-e9f3-4615-80d6-4b5aa27c3f4c" />

Este bloco complementa a estrutura da seção de detalhes, focando na ação de conclusão do projeto. Após o conteúdo da seção de detalhes, o ElevatedButton é exibido, rotulado como "PROJETO CONCLUÍDO". O estilo do botão é definido por _btnStyle(). A funcionalidade principal está no evento onPressed, que chama a função _marcarComoConcluido(p.idProjeto). Essa função é responsável por atualizar o status do projeto para "homologação" no localStorage, persistindo a mudança e avançando o projeto no fluxo de trabalho. O SizedBox adiciona um espaçamento final para melhor estética.

<img width="1096" height="574" alt="Captura de tela 2025-11-29 191941" src="https://github.com/user-attachments/assets/7c42f955-cb22-49cf-942d-f3878766bde6" />

Este código define a barra de navegação de status da tela, implementada em um Row que centraliza seus elementos. O design da barra inclui botões de controle de fluxo condicionalmente: os IconButton para avançar e voltar de tela são visíveis apenas se o usuário for um gerente, ele não é visível para o mecânico . O primeiro IconButton (Icons.arrow_back) navega para a tela AFazer, e o segundo (Icons.arrow_forward) navega para Homologacao. Ambos usam Navigator.pushReplacement para trocar a tela. 

<img width="1154" height="355" alt="Captura de tela 2025-11-29 191329" src="https://github.com/user-attachments/assets/bad74784-ad36-4225-b0cf-6c5eae58f60a" />

Este trecho é responsável pela lógica de inicialização e foco de um projeto específico ao carregar a tela. Ele verifica se um idInicial foi passado para o widget . Se sim, ele cria um idNorm  e usa _projetos.indexWhere  para buscar a posição  desse projeto na lista. Se a posição for válida (pos != -1), a variável _index é atualizada via setState() , garantindo que a visualização inicie diretamente no projeto desejado. O bloco final trata de estados de erro ou lista vazia (_vazio = true, _loadError = true) durante o carregamento inicial.

<img width="1125" height="564" alt="Captura de tela 2025-11-29 201407" src="https://github.com/user-attachments/assets/94fc5ed3-2833-488f-9cb0-ae9b1558b665" />

Esta seção lida com a navegação entre os projetos (seletor de projetos) e inclui uma verificação de sessão de usuário dentro da mesma linha de botões. O widget principal é um Row dentro de um Padding. O primeiro IconButton é usado para navegar para o projeto anterior/próximo no PageView ou lista de projetos filtrados. Sua função onPressed implementa a lógica modular de ajuste de índice (_index = (_index - 1 + _projetosFiltrados.length) % _projetosFiltrados.length;). O segundo IconButton  executa uma verificação de segurança de sessão: ele busca o emaillogado no localStorage; se o email estiver vazio, ele força o redirecionamento (Navigator.pushReplacement) para a tela de Login, protegendo o acesso ao conteúdo.

<img width="1129" height="506" alt="Captura de tela 2025-11-29 201436" src="https://github.com/user-attachments/assets/2c126bee-c435-46fa-bdc0-73b0b703ef39" />
Este bloco define a barra de ícones de navegação para o topo da tela, dentro de um Row. O primeiro IconButton  exibe o ícone de perfil (Icons.person) e é responsável por navegar para a tela de Perfil, passando o emaillogado como parâmetro para que a tela possa exibir os dados do usuário atual. O segundo IconButton  exibe uma seta para baixo (Icons.keyboard_arrow_down_outlined) e é crucial para a navegação sequencial entre projetos: o evento onPressed utiliza a operação de módulo (%) para avançar o _index na lista de projetos filtrados (_projetosFiltrados.length), garantindo que a navegação retorne ao início da lista quando o último item é alcançado.

<img width="767" height="275" alt="Captura de tela 2025-11-29 201509" src="https://github.com/user-attachments/assets/b4ab0c81-4a32-4545-b38c-98524c29c695" />
Esta função, chamada ButtonStyle _btnStyle(), é um método de estilo reutilizável que define o visual dos ElevatedButton utilizados no aplicativo (como o botão "PROJETO CONCLUÍDO"). Ela retorna um estilo com fundo transparente (backgroundColor: Colors.transparent), possui uma borda branca de espessura 1.2 (BorderSide), aplica um padding simétrico para dar espaço ao texto, e arredonda levemente os cantos (borderRadius: BorderRadius.circular(5)), garantindo um visual padronizado e limpo para os botões de ação.

<img width="1066" height="560" alt="Captura de tela 2025-11-29 201446" src="https://github.com/user-attachments/assets/20b8a7ac-f221-4556-aa1e-49d6ad902497" />
O Widget _barraPesquisa() define o componente de interface para a busca. Ele retorna um TextField que, no evento onChanged, chama a função _filtrar, permitindo a busca em tempo real. O visual é customizado via InputDecoration, onde o hintText é "Pesquisar por ID" e o campo possui um ícone de pesquisa (Icons.search) como prefixIcon. O estilo é configurado para ter fundo preenchido (filled: true) com uma cor escura, e as bordas (OutlineInputBorder) são setadas com BorderRadius.zero (bordas quadradas) e linha branca para manter a padronização visual da aplicação.

<img width="920" height="429" alt="Captura de tela 2025-11-29 201453" src="https://github.com/user-attachments/assets/920d838c-7de4-47ff-b75c-7eaa3ee47006" />
Esta função, Widget _linha(String titulo, String valor), é uma função utilitária de construção de interface utilizada para exibir as propriedades detalhadas de um projeto (como 'POTÊNCIA' e seu valor). Ela retorna um Padding que envolve um Row com alinhamento spaceBetween (MainAxisAlignment.spaceBetween), garantindo que o titulo e o valor fiquem nas extremidades opostas da linha. A reutilização dessa função garante a padronização visual de todas as linhas de dados na tela de detalhes do projeto.

<img width="1181" height="419" alt="Captura de tela 2025-11-29 231702" src="https://github.com/user-attachments/assets/19b03258-7c65-4fa7-aafb-a76f86601296" />

Esta função, void _navigateToSection(Map<String, dynamic> item), é uma lógica de redirecionamento de status utilizada após uma busca global por ID. Ela sanitiza o ID e o status do projeto e, em seguida, verifica qual tela o projeto pertence. Se o status for 'andamento', o usuário é levado para a tela Andamento; se for 'homologação', é levado para a tela Homologacao. Se o status for 'a fazer', ele permanece na tela atual (AFazer). Em todos os casos, o Navigator.pushReplacement é usado para substituir a tela atual, e o idInicial é passado para que a tela de destino saiba qual projeto deve focar.

<img width="830" height="470" alt="Captura de tela 2025-11-29 231902" src="https://github.com/user-attachments/assets/f73c96d7-65ef-4dd1-81eb-d315d47f0757" />

Este é o início da função assíncrona _loadProjetos(), responsável por carregar os dados. O bloco inicial setState reseta o estado da tela, definindo _loading = true para exibir o indicador de carregamento e zerando as listas de estado. Em seguida, o código tenta ler a string JSON (raw) do localStorage. Se o raw for nulo ou vazio , o estado _vazio é marcado como true, e todas as listas de projetos são zeradas, finalizando o carregamento (_loading = false) e exibindo a mensagem de lista vazia.

<img width="1198" height="553" alt="Captura de tela 2025-11-29 231628" src="https://github.com/user-attachments/assets/6a5b0c33-0581-4146-a012-99b618b4eee1" />

Este bloco de código faz o processamento e filtragem dos dados lidos do localStorage. Ele primeiro decodifica o JSON (raw) para criar a lista completa de projetos e, em seguida, mapeia essa lista para a variável _todosProjetos, que guarda a versão crua dos dados em formato Map. O código então mapeia a lista para a lista loaded no formato de objetos Projeto com tratamento de erro (try/catch). Finalmente, a lista _projetos é populada, filtrando a lista loaded para incluir apenas os projetos cujo status (p.status) contenha 'a fazer', garantindo que a tela exiba somente projetos ativos na sua seção.

<img width="1195" height="586" alt="Captura de tela 2025-11-29 232014" src="https://github.com/user-attachments/assets/debf076a-b2eb-43fb-b6ff-fca893a03be8" />

Este é o bloco condicional principal do método build, responsável por renderizar o estado da tela. O primeiro if (Linhas 4-9) exibe o CircularProgressIndicator (carregando) se a variável _loading for true. O segundo if (Linhas 12-35) lida com o estado de lista vazia (_vazio || _projetosFiltrados.isEmpty): ele exibe a barra de pesquisa e a navegação da seção, mas centraliza uma mensagem de 'Nenhum projeto A FAZER' na tela. Nesta view, os botões de navegação lateral estão desabilitados (onPressed: null) para evitar erro de índice, mas o botão de Perfil permanece ativo na parte inferior.

<img width="1075" height="293" alt="Captura de tela 2025-11-29 231924" src="https://github.com/user-attachments/assets/5ae613f8-a233-4e42-89b2-df8559471669" />

Esta função, Future<void> _abrirAssinatura, é o primeiro passo para o fluxo de Aprovação/Reprovação do projeto. Ela usa await Navigator.push para abrir a tela de Assinatura, que permite ao usuário desenhar sua assinatura digital e confirmar a ação. A função é assíncrona porque aguarda o resultado (result) da tela Assinatura. São passados parâmetros cruciais como o idProjeto, o status desejado (aprovado: true/false), e o emailUsuario logado, preparando a tela de destino para a ação específica.

<img width="1007" height="552" alt="Captura de tela 2025-11-29 231745" src="https://github.com/user-attachments/assets/f6d112e1-c9d2-4d2f-8db2-4075028cd1b3" />

Este trecho faz parte do processamento do resultado da assinatura, focando na recuperação de dados do projeto. Ele primeiro tenta carregar dados de uma variável local (projetos_local) e, se falhar, carrega os dados originais do localStorage (projetos). A parte principal é o loop for, que itera sobre a lista de projetos. Quando o idProjeto é encontrado, ele recupera os dados de assinatura existentes (assinaturaBase64 e emailAprovador) do item, garantindo que a informação histórica seja preservada antes de aplicar o novo status.

<img width="1080" height="373" alt="Captura de tela 2025-11-29 231731" src="https://github.com/user-attachments/assets/f7a1c218-b2f5-4f03-97ec-2f6780576c0f" />

Esta parte do código verifica o resultado (aprovadoResult).
Se true (Aprovado): O projeto é atualizado localmente para 'EM ANDAMENTO' (_atualizarProjetoLocal), e o usuário é redirecionado imediatamente para a tela Andamento usando Navigator.pushReplacement.
Se false (Reprovado): O projeto é atualizado localmente para 'REPROVADO' (_atualizarProjetoLocal), e a função await _loadProjetos() é chamada para recarregar a lista de projetos. Este recarregamento remove o projeto reprovado da lista "A FAZER", atualizando a visualização do usuário.

<img width="1166" height="486" alt="Captura de tela 2025-11-29 231809" src="https://github.com/user-attachments/assets/88638b6e-2f10-4433-b56b-0937dcd68243" />

Esta função, void _atualizarProjetoLocal(...), é a rotina de persistência de dados de baixo nível. Ela decodifica a lista de projetos do localStorage , itera sobre ela usando um loop for , e, ao encontrar o projeto pelo idProjeto, aplica todas as atualizações de estado: define o novoStatus, marca mostrarAprovacao como false, e armazena a nova assinaturaBase64 e emailAprovador. Por fim, a lista de projetos é codificada de volta para JSON e salva no localStorage do navegador, finalizando a persistência dos dados.

<img width="1014" height="618" alt="Captura de tela 2025-11-29 232813" src="https://github.com/user-attachments/assets/b0fbfe66-4324-4c15-95ca-b62badd2d98c" />

Este bloco define a estrutura de imports, o widget principal e as variáveis de estado. O Assinatura é um StatefulWidget que recebe três parâmetros obrigatórios (required): idProjeto, aprovado (indicando se é um fluxo de aprovação ou reprovação), e emailUsuario (o e-mail do aprovador logado). A classe de estado (_AssinaturaState) declara as variáveis centrais para o mecanismo de assinatura: _repaintKey, que é a chave global para salvar a assinatura; List<Offset?> _points, que armazena as coordenadas dos traços desenhados; e _salvando, que controla o indicador de progresso durante o salvamento.

<img width="1069" height="582" alt="Captura de tela 2025-11-29 232901" src="https://github.com/user-attachments/assets/2b02cd4b-ca0f-4500-929c-ec59d28a982a" />

Este trecho de código renderiza a área de desenho da assinatura e configura a captura de toque. O componente chave é o RepaintBoundary (associado ao _repaintKey), que delimita a área que será salva como imagem. O Container define o fundo da área de desenho como branco. O GestureDetector é ativado para capturar os gestos: os eventos onPanStart (início do traço) e onPanUpdate (movimento do traço) calculam a posição local do toque dentro do RenderBox e adicionam essas coordenadas na lista _points, sendo seguidos por setState() para redesenhar o traço em tempo real.

<img width="990" height="568" alt="Captura de tela 2025-11-29 232913" src="https://github.com/user-attachments/assets/1f86cbfc-e24f-4223-88f1-981b90b9a82c" />

Esta seção finaliza a área de desenho e inicia a barra de botões de ação. Dentro do GestureDetector, o componente CustomPaint usa a classe _SignaturePainter(_points) para transformar os pontos registrados em linhas visíveis, preenchendo o espaço disponível (SizedBox.expand). Abaixo da área de desenho, o Padding e o Row organizam os botões de ação. O primeiro botão (OutlinedButton) é o botão principal de _salvarAssinatura, que usa um estilo customizado e, ao ser pressionado, inicia o processo de conversão do desenho em Base64 e persistência dos dados.

<img width="977" height="482" alt="Captura de tela 2025-11-29 232927" src="https://github.com/user-attachments/assets/08184f45-7f20-44f8-ac4d-173cc50fb203" />

Este print mostra o botão de "Limpar", que complementa a barra de ações. O OutlinedButton está posicionado ao lado do botão de salvar e, ao ser pressionado (onPressed: _limpar), executa a função _limpar(), que simplesmente reseta a lista _points para um estado vazio via setState(), removendo o traço da tela e permitindo ao usuário começar o desenho novamente. O botão também utiliza o estilo customizado para manter a padronização visual da aplicação.

<img width="1019" height="566" alt="Captura de tela 2025-11-29 232836" src="https://github.com/user-attachments/assets/5eb9b8f7-96b3-4ea0-bf87-1f01eeb1a704" />

Este é o bloco inicial da função _salvarAssinatura, responsável pela captura da imagem e persistência da assinatura no registro de login. O código primeiro salva a assinatura como uma "foto" (boundary.toImage), transforma a imagem em dados binários PNG e os codifica em uma assinaturaBase64 (uma string de texto). Em seguida, ele carrega a lista logins do localStorage e busca o registro do widget.emailUsuario. Se encontrado, a assinaturaBase64 é salva no perfil do usuário, e o widget.idProjeto é adicionado à lista pedidosAprovados (somente se widget.aprovado for true), garantindo que a assinatura seja salva para uso futuro e o histórico de aprovações seja mantido.

<img width="916" height="430" alt="Captura de tela 2025-11-29 232936" src="https://github.com/user-attachments/assets/8126ad74-648b-4d32-8c30-8d214cdce685" />

Esta é a classe _SignaturePainter, o motor gráfico que desenha a assinatura. Ela implementa o método paint, que define o Paint() (pincel) com color: Colors.black e espessura 3. O loop for é o coração do desenho: ele itera sobre a lista de points e, sempre que encontra dois pontos sequenciais válidos (!= null), usa canvas.drawLine para traçar a linha entre eles. Isso conecta os pontos capturados pelo GestureDetector, recriando o traço da assinatura na tela. O método shouldRepaint sempre retorna true para garantir que a tela seja redesenhada a cada novo ponto capturado.

<img width="190" height="387" alt="Captura de tela 2025-11-29 233459" src="https://github.com/user-attachments/assets/5cd9f28a-828c-41ad-97b2-1e216c35676a" />

Pasta classes que possui todas as classes utilizadas ao decorrer do desenvolvimento do aplicativo, essenciais para estruturar e validar as informações. Essas classes definem desde o objeto Projeto e seus status (A Fazer/Andamento) até os detalhes de customização.

<img width="1120" height="485" alt="Captura de tela 2025-11-30 090307" src="https://github.com/user-attachments/assets/b6cef52e-c275-4f50-a18b-70b5a45bb202" />

Esta parte do código define as variáveis de estado e o início da tela. Ele declara as listas padrão para gerenciamento de projetos: _projetos (projetos na homologação), _projetosFiltrados, _todosProjetos (dados brutos), e _sugestoes. As variáveis de controle de estado (_loading, _vazio, _index) também são inicializadas. A parte única desta tela é a declaração de variáveis para a Assinatura Final: _repaintKeyFinal (chave para captura da imagem), _pointsFinal (lista de coordenadas do traço) e _desenhando (controle do estado de desenho). O método initState define o _loadProjetos() como a primeira ação ao carregar a tela.

<img width="1093" height="604" alt="Captura de tela 2025-11-30 090335" src="https://github.com/user-attachments/assets/89f22716-0345-488a-ad57-09bf5566cbdf" />

Esta parte inicial da função Future<void> _loadProjetos() lida com o reset de estado e a leitura do localStorage. O setState inicial define _loading = true e limpa as sugestões. O código então tenta ler a string JSON (raw) do localStorage na chave 'projetos'. Se o raw for nulo ou vazio, o estado _vazio é marcado como true, todas as listas são zeradas e o carregamento é finalizado, resultando na exibição da mensagem de lista vazia. Se o JSON for encontrado, ele é decodificado, e a lista de projetos é preparada e salva na variável _todosProjetos, que guarda a versão bruta dos dados.

<img width="1087" height="573" alt="Captura de tela 2025-11-30 090408" src="https://github.com/user-attachments/assets/cd6e151a-7c08-42ec-8fb2-bf9ecd301b5e" />

Este trecho finaliza o processamento dos dados e implementa a lógica de foco em um projeto específico. O código mapeia a lista de dados brutos para objetos Projeto tipados (loaded) e filtra para que a lista _projetos contenha apenas itens cujo status contiver 'HOMOLOG' (Homologação). Em seguida, a lógica de redirecionamento pós-busca é executada: se um widget.idInicial (vindo de outra tela ou busca) for fornecido, o código tenta encontrar o projeto na lista _projetos para definir o _index; se o projeto não estiver na lista de homologação, ele busca o ID em _todosProjetos e, se encontrado, chama _navigateToSection(found) para enviar o usuário para a seção (AFazer ou Andamento) correta, garantindo que o projeto não fique "preso" na tela errada.

<img width="1079" height="513" alt="Captura de tela 2025-11-30 090503" src="https://github.com/user-attachments/assets/c500df64-2855-4d7a-b363-37dd669892b6" />

Este bloco define o mecanismo de captura do traço para a Assinatura Final. A função _campoAssinaturaFinal() retorna um Listener que captura eventos de toque e movimento. O evento onPointerDown (início do toque) e onPointerMove (movimento) calculam a posição local do toque dentro do RenderBox e adicionam essas coordenadas na lista _pointsFinal, sendo seguidos por setState() para redesenhar o traço em tempo real na tela. A variável _desenhando é ativada para garantir que o movimento só registre pontos se o toque começou na área correta.

<img width="1217" height="486" alt="Captura de tela 2025-11-30 090520" src="https://github.com/user-attachments/assets/db324d6b-482e-4e34-8129-32e45adb41e5" />

Este print finaliza a lógica de captura e define o componente visual da área de assinatura. O evento onPointerUp (fim do toque) marca _desenhando = false e adiciona um ponto null na lista _pointsFinal para separar traços distintos na assinatura. O componente visual é um RepaintBoundary (associado ao _repaintKeyFinal) que delimita a área de captura. Dentro dele, um Container define o fundo da área de desenho como branco e o CustomPaint utiliza o _SignaturePainter para renderizar as linhas dos pontos registrados, formando a assinatura. A função void _limparAssinaturaFinal() permite que o usuário resete a lista _pointsFinal para refazer o desenho.

<img width="1186" height="578" alt="Captura de tela 2025-11-30 090536" src="https://github.com/user-attachments/assets/5ca4e385-5b7b-4ddc-bcc4-23ecccf74a6b" />

Esta parte do código contém as funções assíncronas para digitalização da assinatura e verificação inicial da Homologação. A função _capturarAssinaturaFinalBase64() usa a chave _repaintKeyFinal para salvar a imagem da assinatura, converte a imagem em bytes PNG e codifica o resultado em uma string Base64 que é retornada para ser salva. A função _finalizarHomologacao() inicia o processo de conclusão. Ela primeiro verifica se o campo de assinatura (_pointsFinal) está vazio, exibindo um SnackBar se o usuário não tiver assinado. Em seguida, ela tenta gerar a assinaturaBase64 e exibe um erro se a captura falhar.

<img width="919" height="417" alt="Captura de tela 2025-11-30 090547" src="https://github.com/user-attachments/assets/97438480-4b1d-4704-bb54-18f33c261bb8" />

Este trecho pertence à função _finalizarHomologacao() e salva os dados atualizados no localStorage. O código decodifica o objeto JSON de projetos salvos. Em seguida, um loop "for" procura na lista para encontrar o projeto correspondente ao idProjeto. Ao encontrá-lo, o código atualiza o registro do projeto definindo o "assinaturaFinal" com a assinaturaBase64 capturada, muda o "status" para "concluído" e registra a "dataHomologacao" com a data e hora atuais, completando o fluxo do projeto.

<img width="1202" height="358" alt="Captura de tela 2025-11-30 090614" src="https://github.com/user-attachments/assets/da4f3166-1509-4324-a885-46a371f3afff" />

Esta função, Widget _imgBase64(String base64str), é essencial para exibir as assinaturas já salvas. Ela verifica se a string está vazia, retornando uma mensagem de "Nenhuma assinatura" se for o caso. Se a string não estiver vazia, ela usa base64Decode(raw) para converter a string Base64 de volta para bytes de imagem. Por fim, ela retorna um Image.memory(bytes) dentro de um Container com borda, garantindo a exibição segura da assinatura na tela.

<img width="1224" height="557" alt="Captura de tela 2025-11-30 090633" src="https://github.com/user-attachments/assets/4dcda63c-8497-4fdf-bc8c-c7dc523cbf30" />

Esta parte do método build mostra a estrutura condicional para o estado de lista vazia. O if (_vazio || _projetosFiltrados.isEmpty) renderiza uma interface simplificada: exibe a barra de pesquisa (_barraPesquisa), o título da seção (_title), e uma mensagem centralizada de "Nenhum projeto em homologação". Os botões de navegação lateral (setas) são mantidos, mas desabilitados (onPressed: () {}) para evitar erros de índice em uma lista vazia, enquanto o botão de Perfil permanece ativo na parte inferior.

<img width="1184" height="528" alt="Captura de tela 2025-11-30 090654" src="https://github.com/user-attachments/assets/9dc4d11d-1ece-4428-a414-ac179d03b4d5" /> 

Este print mostra o início do layout da tela principal (Scaffold), crucial quando há projetos para exibir. O Expanded envolve o SingleChildScrollView, que permite a rolagem do conteúdo do projeto. Uma lógica condicional é aplicada à rolagem: physics: _desenhando ? const NeverScrollableScrollPhysics() : const BouncingScrollPhysics(). Isso significa que, se o usuário estiver ativamente desenhando a assinatura final (_desenhando = true), a rolagem é bloqueada para evitar que o traço seja interrompido pelo movimento da tela. Abaixo, o Container exibe a lista de sugestões (_sugestoes) se esta não estiver vazia, como nas telas anteriores.

<img width="1069" height="532" alt="Captura de tela 2025-11-30 090716" src="https://github.com/user-attachments/assets/64ab6e50-651d-4ecb-bb49-f1067af9eac4" />

Este bloco do método build exibe a seção de assinaturas e detalhes de customização. Ele utiliza as funções _title, _info, _foto e _btnDetalhes para montar a visão geral do projeto. A área de assinaturas é estruturada em torno do _imgBase64(p.assinaturaAprovador) (assinatura do Administrador) e o _campoAssinaturaFinal() (área de desenho para a homologação). Abaixo do campo de desenho, o código verifica se há uma assinatura final registrada (if (p.assinaturaFinal.isNotEmpty)), exibindo-a na tela Homologação.

<img width="1190" height="466" alt="Captura de tela 2025-11-30 090734" src="https://github.com/user-attachments/assets/51cc6d0e-decf-491c-b18e-04c74f2d626d" />

A função Widget _bottomButtons(Projeto p) define a barra de navegação inferior e o botão de ação principal. A Row centralizada contém os botões de seta (cima/baixo) para a navegação sequencial de projetos (_index com lógica de módulo) e o botão de Perfil. Abaixo da navegação, um ElevatedButton chama a função _finalizarHomologacao(p.idProjeto). Este é o botão de "Finalizar Homologação", sendo o ponto de conclusão do projeto, onde o status é alterado para "concluído" no localStorage.

<img width="1164" height="372" alt="Captura de tela 2025-11-30 090926" src="https://github.com/user-attachments/assets/f6c2d355-e823-4391-9e88-1e5703c08bc6" />

Estes blocos definem componentes reutilizáveis para a exibição de informações detalhadas. A função _btnDetalhes(Projeto p) retorna um ElevatedButton que, ao ser pressionado, navega para a tela Detalhes (Navigator.push), passando o ID e o Modelo do projeto. A função _linha(String t, String v) retorna um Row formatado que exibe a string t ( quw recebe o rótulo ou a categoria da informação. Quando chama _linha("FABRICAÇÃO") a string t recebe "FABRICAÇÃO") e a string v (que recebe o dado ou conteúdo real que corresponde ao rótulo. Quando chama _linha( p.potencia), a string v recebe o valor da propriedade p.potencia do seu objeto) lado a lado, usando MainAxisAlignment.spaceBetween para garantir que as informações de customização e especificação sejam apresentadas de forma organizada e padronizada.

<img width="1075" height="398" alt="Captura de tela 2025-11-30 090943" src="https://github.com/user-attachments/assets/56cf5400-2858-4d85-b129-8bdb0569dfd4" />

A classe _SignaturePainter estende CustomPainter e é a responsável por desenhar a assinatura na tela. O método principal é o paint(Canvas canvas, Size size), que define o Paint() (o "pincel") com color: Colors.black, espessura (strokeWidth) de 3, e extremidades arredondadas (StrokeCap.round).O loop for: ele percorre a lista de coordenadas points (que foram capturadas pelo toque do usuário) e, se dois pontos sequenciais (p1 e p2) não forem nulos, ele usa canvas.drawLine(p1, p2, paint) para traçar uma linha reta entre eles. Ao conectar rapidamente milhares desses pequenos segmentos de linha, ele recria o traço contínuo da assinatura na área de desenho. A classe também tem o método shouldRepaint que sempre retorna true, garantindo que a tela seja redesenhada imediatamente a cada novo ponto capturado.

<img width="1135" height="485" alt="Captura de tela 2025-11-30 093902" src="https://github.com/user-attachments/assets/be61c9f3-e8f2-444e-949c-f78e57a19c8c" />

Esta parte do código inicia o carregamento dos dados de autenticação. O método initState define a função assíncrona _loadUsuarios() como a primeira ação ao carregar a tela, garantindo que as credenciais estejam disponíveis. A função _loadUsuarios() usa rootBundle.loadString para ler o arquivo assets/logins.json e decodifica o conteúdo em formato JSON. O código então verifica se os dados são uma lista válida ou um mapa contendo uma lista de funcionarios e insere na lista _usuarios as credenciais, que serão usadas para a autenticação.

<img width="999" height="384" alt="Captura de tela 2025-11-30 093909" src="https://github.com/user-attachments/assets/4d8d0568-23fc-4684-b214-46f6c4475844" />

Este print mostra o tratamento de erros e o feedback visual da função _loadUsuarios(). Se o carregamento do arquivo logins.json for bem-sucedido, a variável _usuariosCarregados é definida como true, e uma mensagem de log indica quantos usuários foram encontrados. No bloco catch, caso ocorra qualquer erro (como arquivo ausente ou JSON inválido), a variável _usuariosCarregados é definida como false, e o código exibe um SnackBar na parte inferior da tela, informando ao usuário que houve um problema ao carregar as credenciais.

<img width="949" height="350" alt="Captura de tela 2025-11-30 093916" src="https://github.com/user-attachments/assets/dec7abdd-e264-4d74-9e1e-04c02fe267bf" />

A função Future<void> _carregarProjetosNoLocalStorage() é a responsável por garantir que o aplicativo tenha dados de projeto na primeira execução. Ela usa rootBundle.loadString para ler o arquivo assets/projeto.json, que contém todos os dados dos projetos. Após a leitura, a string JSON bruta é salva diretamente no html.window.localStorage sob a chave 'projetos'. Assim é salvo as informações localmente, permitindo que as telas subsequentes, como Andamento e AFazer, possam carregar e exibir informações imediatamente.

<img width="857" height="475" alt="Captura de tela 2025-11-30 093928" src="https://github.com/user-attachments/assets/017346a3-900f-43f2-a7a0-06c9606e724c" />

Esta parte inicia o processo de autenticação na função _fazerLogin(). Ele primeiro valida o formulário usando a chave _formKey e, se a validação for ok, define _isLoading = true para exibir o indicador de progresso no botão. A lógica central usa _usuarios.firstWhere para buscar um usuario na lista carregada, verificando se a combinação de email, convertido para minúsculas e sem espaços, e senha digitados corresponde a um registro válido. O Future.delayed simula um pequeno atraso de rede.

<img width="1089" height="533" alt="Captura de tela 2025-11-30 093945" src="https://github.com/user-attachments/assets/6b264753-803c-4987-be48-ea0b12680e86" />

Este print demonstra as ações executadas após um login bem-sucedido. Se a busca do usuário retornar um resultado usuario.isNotEmpty, o código salva as credenciais de sessão no localStorage: o 'cargo' e o 'emailLogado' do usuário são salvos no navegador para serem utilizados novamente. Em seguida, ele verifica se a lista de projetos já existe no localStorage; se for nula ou vazia, a função await _carregarProjetosNoLocalStorage() é chamada para salvar os dados pela primeira vez. Após isso o estado de carregamento é desativado, e o Navigator.pushReplacement direciona o usuário para a tela Andamento, iniciando a aplicação.

<img width="858" height="462" alt="Captura de tela 2025-11-30 093958" src="https://github.com/user-attachments/assets/1b1bc7f4-87db-42c2-8ef9-c46b110e40e7" />

Este bloco trata o fluxo de falha na autenticação e o tratamento de erros. Se as credenciais forem inválidas, o código desativa o estado _isLoading e exibe um SnackBar com a mensagem "Email ou senha incorretos". O bloco catch no final trata erros inesperados durante a tentativa de login (como falha de rede ou dados corrompidos): ele também desativa _isLoading e exibe um SnackBar detalhando o erro, garantindo que a interface seja reativada e o usuário receba um feedback claro.

<img width="933" height="596" alt="Captura de tela 2025-11-30 094240" src="https://github.com/user-attachments/assets/dac91224-9499-40f3-8bcb-ebc47e84f435" />

A imagem mostra a lógica de pré-processamento de assets de imagem no carregamento de dados. A lista todas armazena os nomes de todos os arquivos de imagem disponíveis no projeto. O código utiliza o método where para criar duas listas filtradas: imagensExteriores inclui apenas os arquivos que não contêm a string 'interior' em seus nomes, e imagensInteriores inclui apenas os arquivos que contêm a string 'interior'. Essa separação garante que os carrosséis tenham as imagens de forma organizada e correta.

<img width="926" height="325" alt="Captura de tela 2025-11-30 094247" src="https://github.com/user-attachments/assets/603dfbb7-e839-40f3-9d02-2f168d21551f" />

A função Widget _carrossel(List<String> imagens) é um componente reutilizável que exibe uma galeria de imagens em loop. Ela recebe uma lista de strings ,os caminhos das imagens, e retorna um CarouselSlider. Dentro de CarouselOptions, a propriedade autoPlay: true faz com que as imagens passem automaticamente, height: 240 define a altura, e enableInfiniteScroll: true garante que as imagens fiquem em repetição contínua. A propriedade items utiliza o método map para converter cada string de caminho em um widget Image.asset antes de exibi-lo.

<img width="969" height="578" alt="Captura de tela 2025-11-30 094316" src="https://github.com/user-attachments/assets/49cd2bc1-4323-4aea-a56e-d9fd12cc98b3" />

Este print exibe o formato JSON de um registro de funcionário dentro do arquivo logins.json. Esta estruture de dados define a estrutura do usuário logado e possui campos essenciais como idFunc, nomeFunc, cargo (usado para permissões), email e senha, além de um campo para a assinaturaBase64 do funcionário. É a fonte de dados que o aplicativo usa para autenticar e personalizar a experiência do usuário.

<img width="736" height="373" alt="Captura de tela 2025-11-30 094306" src="https://github.com/user-attachments/assets/2ac56c74-e7a9-4e64-8a83-6dc7d455148d" />

Este print detalha o formato JSON de um registro de projeto dentro do arquivo projeto.json. Este objeto de dados é a base para a classe Projeto e contém todas as especificações técnicas, como idProjeto, status, fabricacao, potencia, modelo, e o caminho da imagem principal. O campo mostrarAprovacao: true é um flag de regra de negócio que indica se os botões de Aprovação/Reprovação devem ser exibidos para aquele projeto específico.

<img width="1004" height="618" alt="Captura de tela 2025-11-30 094056" src="https://github.com/user-attachments/assets/b1efe86c-eebe-4d4c-a3a1-add97def5d10" />

Esta imagem mostra a configuração inicial da tela de Splash Screen, que é exibida enquanto o aplicativo carrega. A classe de estado _SplashScreenState utiliza o SingleTickerProviderStateMixin para prover o ticker necessário para animações. O método initState configura o AnimationController com uma duração de 1500 milissegundos e inicializa a _larguraAnimada usando um Tween<double> que interpola a largura de 25 para 240. O uso de CurvedAnimation com Curves.easeInOutCubic aplica um efeito de suavidade e aceleração à animação.

<img width="1111" height="558" alt="Captura de tela 2025-11-30 094148" src="https://github.com/user-attachments/assets/a882175d-3fba-469e-b282-433b05d95ec6" />

Este trecho de código é da tela de Perfil e demonstra a exibição detalhada dos dados do funcionário. Ele começa exibindo o nome completo ('nomeFunc') em destaque e o cargo ('cargo') em cinza. Abaixo, são utilizadas repetidamente as chamadas da função _info(...) para exibir todos os dados de forma estruturada: informações pessoais ('dataNasc', 'email'), experiência ('tempoAtuacao'), e métricas de desempenho ('projetosConcluidos', 'projetosReprovados'), todos extraídos do objeto de funcionário carregado.

<img width="1045" height="506" alt="Captura de tela 2025-11-30 094208" src="https://github.com/user-attachments/assets/66b8c09c-8c5e-45ac-a86b-e647e1bc3638" />

Esta parte do código define a barra de ações e navegação da tela de Perfil. O Row usa MainAxisAlignment.spaceBetween para alinhar os botões nas extremidades. O primeiro IconButton (Icons.close) simplesmente fecha a tela (Navigator.pop). O segundo IconButton (Icons.logout) é o botão de logout, que, ao ser pressionado, remove o 'emaillogado' e o 'cargo' do localStorage e, em seguida, usa Navigator.pushAndRemoveUntil para voltar para a tela de Login, apagando todo o histórico de navegação e forçando o reinício da sessão.

<img width="1096" height="584" alt="Captura de tela 2025-11-30 094030" src="https://github.com/user-attachments/assets/d4d90e0a-2e2f-4107-9263-9669379695c6" />

Este print mostra os componentes de entrada de texto da tela de Login. O TextFormField do e-mail é ligado ao _emailCtrl e possui um validador que exige o preenchimento. O TextFormField da senha é ligado ao _senhaCtrl e usa a propriedade obscureText: !_senhaVisivel para esconder o texto, ligada ao suffixIcon (o ícone de olho). O IconButton no suffixIcon alterna o estado booleano _senhaVisivel via setState(), permitindo ao usuário exibir ou ocultar a senha digitada.

# Widgets utilizados
* Scaffold - Define o esqueleto básico da tela e o fundo.
* Column - Organiza os widgets verticalmente.
* Row - Organiza os widgets horizontalmente.
* SafeArea - Garante que o conteúdo não seja obscurecido por barras de status do dispositivo.
* Expanded - Faz um widget preencher todo o espaço restante disponível na tela.
* SizedBox - Adiciona espaçamento fixo ou define o tamanho exato de um componente.
* SingleChildScrollView - Permite que o conteúdo interno seja rolável quando excede o tamanho vertical da tela.
* TextFormField - Usado para capturar dados (Email, Senha) na tela de Login.
* ElevatedButton - Botão principal de ação.
* OutlinedButton - Botão de contorno usado para ações secundárias.
* IconButton - Botão que exibe um ícone clicável (setas de navegação, Logout, Perfil).
* CircularProgressIndicator - Exibe o indicador visual de carregamento quando os dados estão sendo buscados.
* Image.asset - Exibe imagens salvas na pasta assets do projeto (fotos de projetos).
* Image.memory - Exibe a assinatura decodificando a string Base64 salva no localStorage.
* ListTile	Componente usado para construir cada item na lista de sugestões de busca.
* ListView.builder	Constrói a lista de widgets de forma dinâmica e eficiente (usado para as sugestões).
* RepaintBoundary	Define a área que deve ser capturada e convertida em imagem (usado na tela Assinatura).
* CustomPaint	Utilizado para desenhar caminhos personalizados na tela (usado com _SignaturePainter para o traço).
* GestureDetector	Captura as interações de toque e arrasto do usuário na área de desenho da assinatura.