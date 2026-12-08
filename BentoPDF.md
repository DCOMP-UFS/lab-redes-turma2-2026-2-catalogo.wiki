# Manual da Solução — BentoPDF

## 1. Apresentação

O manual da solução BentoPDF foi desenvolvido no formato de uma landing page, com o objetivo de orientar gestores e usuários sobre a utilização do serviço, suas funcionalidades e seus procedimentos operacionais.

A página reúne informações sobre a solução, orientações de uso e tutoriais em vídeo, facilitando o treinamento e a autonomia dos usuários.

## 2. Acesso ao manual

O manual está hospedado na mesma instância Amazon EC2 utilizada para a disponibilização do BentoPDF, por meio de um container Docker independente, utilizando o servidor web Nginx.

- **Manual da solução:** [https://rafasp97.github.io/lab-redes-turma2-2026-2-repo-rafasp97/landing-page/](https://rafasp97.github.io/lab-redes-turma2-2026-2-repo-rafasp97/landing-page/)
- **Serviço BentoPDF:** [http://100.54.148.39/](http://100.54.148.39/)

## 3. Tutoriais em vídeo

Para auxiliar no treinamento dos usuários, foram produzidos três tutoriais demonstrando funcionalidades da ferramenta:

- Mesclar arquivos PDF;
- Converter imagens JPG em PDF;
- Excluir páginas de um arquivo PDF.

Os vídeos estão integrados à landing page e também estão armazenados no Google Drive, permitindo o acesso aos arquivos originais e sua utilização em futuras implantações.

**Google Drive:** [Acessar pasta de vídeos](https://drive.google.com/drive/folders/1i48i02YuaXcg6vaa7FQqTLZNlpyNb28f?usp=drive_link)

Os arquivos de vídeo não estão armazenados diretamente no repositório GitHub devido às limitações de tamanho para upload pela interface web da plataforma.

## 4. Roteiro de Avaliação Rápida (3 minutos)

- **Painel Principal:** Acesse o BentoPDF e observe as ferramentas disponíveis para edição, conversão e organização de arquivos PDF.
- **Mesclar arquivos PDF:** Utilize a ferramenta de mesclagem para selecionar dois ou mais arquivos PDF e reuni-los em um único documento.
- **Converter JPG em PDF:** Selecione imagens no formato JPG e utilize a ferramenta de conversão para gerar um arquivo PDF.
- **Excluir páginas:** Abra um documento PDF, selecione as páginas desejadas e utilize a ferramenta de exclusão para removê-las.

**Objetivo do teste:** Verificar a facilidade de utilização, o funcionamento das ferramentas e a eficiência do BentoPDF na manipulação de documentos PDF.


## 4. Estrutura de arquivos

```text
landing-page/
├── index.html
└── videos/
    ├── 1.mp4
    ├── 2.mp4
    └── 3.mp4
```

## 5. Infraestrutura utilizada

| Recurso | Tecnologia |
|---|---|
| Hospedagem | Amazon EC2 |
| Sistema operacional | Ubuntu Server 24.04 LTS |
| Conteinerização | Docker |
| Servidor web do manual | Nginx |
| Desenvolvimento da página | HTML, CSS e JavaScript |
| Armazenamento externo dos vídeos | Google Drive |
| Porta do BentoPDF | 80 |
| Porta do manual | 8081 |

## 6. Considerações sobre a disponibilidade

A hospedagem na AWS tem como finalidade a implantação e a validação da solução em ambiente de testes. A disponibilidade dos endereços informados depende do funcionamento da instância EC2 e da manutenção de seu endereço IP público.

Caso a instância seja encerrada ou tenha seu endereço IP alterado, será necessário atualizar os links de acesso.

---

**Projeto de Redes — 2026.2**  
Manual da Solução para Gestores e Treinamento de Usuários — BentoPDF.
