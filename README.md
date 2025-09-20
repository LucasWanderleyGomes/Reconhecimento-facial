# Reconhecimento facial

# Sistema de Reconhecimento Facial no Google Colab

Este projeto implementa um sistema completo de reconhecimento facial que pode ser executado diretamente no Google Colab. O sistema permite capturar fotos através da webcam, treinar um modelo de machine learning e reconhecer faces em tempo real.

## 📋 Funcionalidades

- **Captura de Fotos**: Utiliza a webcam para capturar fotos de rostos
- **Treinamento de Modelo**: Treina um classificador KNN com as imagens capturadas
- **Reconhecimento em Tempo Real**: Identifica pessoas em novas imagens com indicador de confiança
- **Interface Amigável**: Menu interativo para facilitar o uso

## 🚀 Como Usar

### Pré-requisitos
- Google Colab
- Webcam funcionando
- Navegador atualizado (Chrome recomendado)

### Passo a Passo

1. **Abrir o Colab**: 
   - Acesse [Google Colab](https://colab.research.google.com/)
   - Crie um novo notebook

2. **Executar o Código**:
   - Copie e cole o código completo na primeira célula
   - Execute a célula com `Ctrl+Enter` ou clicando no botão de play

3. **Permitir Acesso à Webcam**:
   - Quando solicitado, permita o acesso à sua webcam
   - Clique em "Capturar" para cada foto

4. **Menu de Opções**:
   - **Opção 1**: Capturar fotos de uma pessoa
     - Digite o nome da pessoa
     - Informe quantas fotos deseja capturar (10-15 é suficiente)
     - Siga as instruções para capturar cada foto
   
   - **Opção 2**: Treinar o modelo
     - O sistema usará todas as fotos capturadas para treinar o classificador
   
   - **Opção 3**: Reconhecer faces
     - Tire uma nova foto e o sistema tentará reconhecer as pessoas
   
   - **Opção 4**: Sair do programa

## 📁 Estrutura de Arquivos

O sistema criará automaticamente os seguintes arquivos e pastas:

```
/minhas_fotos/
  /nome_pessoa_1/
    nome_pessoa_1_0.jpg
    nome_pessoa_1_1.jpg
    ...
  /nome_pessoa_2/
    nome_pessoa_2_0.jpg
    ...
/modelo_treinado.pkl    # Modelo treinado salvo
```

## ⚙️ Personalização

### Adicionar Mais Pessoas
1. Execute a Opção 1 com um novo nome
2. Capture as fotos da nova pessoa
3. Execute a Opção 2 novamente para retreinar o modelo com todas as pessoas

### Ajustar Precisão
Para melhorar a precisão:
- Capture mais fotos por pessoa (15-20)
- Use diferentes ângulos e expressões faciais
- Certifique-se de ter boa iluminação

## 🔧 Solução de Problemas

### Webcam Não Funciona
- Verifique as permissões do navegador
- Tente usar o Chrome se estiver em outro navegador
- Reinicie o runtime do Colab se necessário

### Baixa Precisão
- Capture mais fotos de treinamento
- Certifique-se de que o rosto esteja bem visível nas fotos
- Evite fundos muito movimentados

### Erros de Execução
- Reinicie o runtime (`Runtime > Restart runtime`)
- Execute todas as células novamente

## 📝 Notas Técnicas

- O sistema usa Haar Cascades para detecção de faces
- Utiliza K-Nearest Neighbors (KNN) para classificação
- As imagens são redimensionadas para 100x100 pixels em tons de cinza
- O modelo é salvo usando a biblioteca pickle

## 👨‍💻 Autor

Desenvolvido para funcionar no Google Colab com Python e OpenCV.

## 📄 Licença

Este projeto é para fins educacionais. Sinta-se à vontade para modificar e distribuir.