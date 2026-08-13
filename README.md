<div align="center">

# DMS Study Lab

### Driver Monitoring System · projeto independente de estudo e experimentação

Um ambiente web criado para explorar, na prática, como tecnologias de visão computacional podem ser utilizadas para observar **atenção, fadiga e comportamento de um condutor**.

<br>

![Status](https://img.shields.io/badge/status-em_desenvolvimento-ffb454?style=flat-square)
![Projeto](https://img.shields.io/badge/projeto-autoral-64f4ac?style=flat-square)
![Código](https://img.shields.io/badge/código-fechado-11181b?style=flat-square)
![Uso](https://img.shields.io/badge/finalidade-estudo-5b8cff?style=flat-square)

<br>

### [ACESSAR O DMS STUDY LAB →](https://dms-study-lab-codigo.vercel.app/)

<br>

**Desenvolvido por Bruno A. Vasconcellos**

</div>

---

## Sobre o projeto

O **DMS Study Lab** nasceu como um projeto pessoal para estudar uma área que sempre considerei interessante: sistemas capazes de observar o comportamento de um motorista e identificar situações que podem representar perda de atenção ou sinais de fadiga.

Em vez de desenvolver apenas pequenos testes separados, decidi transformar o estudo em uma experiência completa no navegador.

O resultado é uma aplicação que utiliza a câmera do dispositivo para acompanhar alguns sinais visuais do usuário e representar essas informações através de uma interface inspirada em sistemas de monitoramento automotivo.

O projeto também possui um ambiente de demonstração com um personagem humano 3D, permitindo simular diferentes situações sem a necessidade de utilizar uma webcam.

---

## O que o DMS observa

Durante os experimentos, o sistema pode acompanhar diferentes comportamentos e situações, como:

* abertura e fechamento dos olhos;
* piscadas;
* períodos prolongados com os olhos fechados;
* possíveis bocejos;
* direção aproximada da cabeça;
* direção do olhar;
* perda parcial da visibilidade do rosto;
* condições inadequadas de iluminação;
* presença de acessórios no rosto;
* gestos realizados com as mãos;
* presença contextual de um telefone;
* mudanças que possam indicar possível distração ou fadiga.

Esses sinais são avaliados em conjunto para alimentar a interface de monitoramento.

Nenhum deles, isoladamente, deve ser interpretado como uma conclusão definitiva sobre o estado da pessoa.

---

## Uma parte importante do projeto: a simulação

Além do monitoramento utilizando uma câmera real, desenvolvi um **modo de demonstração**.

Nesse modo, um personagem humano 3D representa situações que podem ocorrer durante uma viagem.

Ele pode, por exemplo:

* piscar;
* manter os olhos fechados;
* bocejar;
* movimentar a cabeça;
* alterar a direção do olhar;
* utilizar óculos;
* apresentar o rosto parcialmente obstruído;
* realizar gestos;
* interagir com um telefone.

Isso permite observar como a interface do DMS reage a diferentes cenários de maneira controlada.

> O personagem 3D representa situações simuladas. Ele não é utilizado como prova de precisão do sistema.

---

## Objetivo

O objetivo do DMS Study Lab não é competir com soluções automotivas comerciais.

Ele existe principalmente como um **laboratório pessoal de desenvolvimento**, reunindo diferentes áreas que eu queria explorar em um único projeto:

**visão computacional**, **interfaces**, **análise de comportamento**, **experiências web**, **modelos 3D** e **processamento em tempo real**.

É também uma forma de documentar minha evolução desenvolvendo projetos maiores, onde diferentes tecnologias precisam trabalhar juntas para formar uma experiência única.

---

## Privacidade

A privacidade foi uma das preocupações durante o desenvolvimento.

Quando o modo de câmera é utilizado:

* o acesso à webcam precisa ser autorizado pelo próprio usuário;
* o processamento acontece diretamente no navegador;
* a aplicação não possui sistema de contas;
* não existe banco de dados biométrico;
* o vídeo da câmera não é armazenado;
* imagens da webcam não são enviadas para um servidor pelo projeto;
* os estados utilizados durante a análise permanecem apenas durante a sessão.

Fechar a página encerra o processamento.

---

## Por que o código é fechado?

Este repositório existe apenas como **apresentação pública do DMS Study Lab**.

O código-fonte utilizado no desenvolvimento é mantido em um repositório privado.

Essa decisão foi tomada porque o DMS é um projeto autoral que continua em desenvolvimento e representa uma parte importante do meu processo pessoal de estudo, experimentação e construção de portfólio.

Manter o código fechado também permite que eu continue modificando livremente sua arquitetura, experimentando abordagens diferentes e evoluindo o projeto sem tratá-lo, neste momento, como uma biblioteca ou solução destinada à reutilização por terceiros.

Portanto:

> **O acesso público à demonstração não representa autorização para copiar, redistribuir, reproduzir ou comercializar o projeto ou partes de sua implementação.**

Atualmente não estou buscando contribuições, forks ou pull requests para o DMS Study Lab.

---

## Estado atual

O projeto continua evoluindo.

Hoje já é possível experimentar:

| Recurso                         | Estado           |
| ------------------------------- | ---------------- |
| Interface principal do DMS      | ✅ Funcional      |
| Monitoramento utilizando webcam | ✅ Funcional      |
| Observação de olhos e piscadas  | ✅ Experimental   |
| Sinais relacionados à fadiga    | ✅ Experimental   |
| Direção aproximada da cabeça    | ✅ Experimental   |
| Direção aproximada do olhar     | ✅ Experimental   |
| Identificação de bocejo         | ✅ Experimental   |
| Contexto envolvendo telefone    | 🧪 Em estudo     |
| Gestos de mão                   | 🧪 Em estudo     |
| Visibilidade e oclusão facial   | 🧪 Em estudo     |
| Ambiente humano 3D              | ✅ Funcional      |
| Cenários simulados              | ✅ Funcional      |
| Uso automotivo real             | ❌ Fora do escopo |

Como todo projeto experimental, ainda existem comportamentos sendo ajustados, falsos positivos e situações em que o sistema pode interpretar incorretamente aquilo que está observando.

Isso faz parte do processo de desenvolvimento.

---

## Não é um sistema automotivo certificado

O DMS Study Lab é uma demonstração tecnológica e um ambiente de estudo.

Ele:

* não possui certificação automotiva;
* não foi homologado para veículos;
* não passou por validação de segurança automotiva;
* não deve ser utilizado como sistema de segurança durante uma condução real;
* não fornece diagnóstico médico;
* não determina clinicamente se uma pessoa está cansada ou sonolenta;
* pode apresentar classificações incorretas.

Sistemas reais de monitoramento de condutores passam por processos de engenharia, validação, testes e certificações muito mais extensos.

---

## Tecnologias por trás do projeto

Apesar de este repositório não ter como objetivo documentar a implementação técnica, o DMS Study Lab foi construído combinando tecnologias modernas para aplicações web, visão computacional e gráficos 3D.

Entre elas estão:

`React` · `TypeScript` · `MediaPipe` · `Three.js` · `WebGL` · `WebAssembly` · `Vite` · `Vercel`

O processamento principal acontece diretamente no navegador.

---

## Demonstração online

A versão atual pode ser acessada diretamente pelo navegador:

### **https://dms-study-lab-codigo.vercel.app/**

Recomenda-se utilizar um navegador moderno e permitir o acesso à câmera caso queira experimentar o modo de monitoramento ao vivo.

Também é possível explorar partes do ambiente utilizando o modo de demonstração.

---

## Sobre o desenvolvimento

O DMS Study Lab é um daqueles projetos que começaram a partir de uma ideia simples e foram aumentando de tamanho conforme novas possibilidades surgiam.

O que inicialmente poderia ser apenas um pequeno detector de olhos fechados acabou se transformando em um ambiente com análise de diferentes sinais, interface própria, estados de atenção, demonstrações controladas e um personagem humano 3D capaz de representar diversos comportamentos.

E o projeto ainda não está finalizado.

Novas experiências, ajustes e melhorias continuarão sendo adicionados conforme avanço nos estudos.

---

<div align="center">

<br>

### DMS Study Lab

**Projeto independente de estudo e desenvolvimento**

Código-fonte privado · Todos os direitos reservados

<br>

Desenvolvido por **Bruno A. Vasconcellos**

[![Demo](https://img.shields.io/badge/abrir-demonstração_online-64f4ac?style=for-the-badge)](https://dms-study-lab-codigo.vercel.app/)

</div>
