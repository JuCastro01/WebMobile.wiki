
### Definição:

-Flexbox/Flexcontainer é uma tag utilizada no CSS para alinhar conteúdos, distribuir espaços e criar layouts em um único bloco mesmo quando as dimensões desses itens é desconhecida.

-Para cria-lo basta definir a configuração "Display" para "flex".

### Propriedades:

-As propriedades do flexbox são:
* flex-direction-> define em qual direção o container empilha os itens.
* flex-wrap-> especifica se os itens possuem ou não a propriedade "wrap" (de se ajustar a largura da janela).
* flex-flow-> é um atalho para definir as propriedades flow e wrap de uma vez.
* justify-content-> usado pala justificar os itens em um container.
* align-items-> alinha os itens em um container.
* align-content-> alinha as linhas do container.

```html

<!DOCTYPE html>
<html>
<head>
<style>
.flex-container {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #6d1c8d;
}

.flex-container > div {
  background-color: #f1f1f1;
  margin: 10px;
  padding: 20px;
  display: flex;
  align-items: center;
  font-size: 30px;
  justify-content: center;
}
</style>
</head>
<body>

<h1>Exemplo de flexbox:</h1>

<div class="flex-container">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
</body>
</html>

```
https://github.com/JuCastro01/WebMobile/blob/main/ExemploFlexbox.html

### Resultado:

![image](https://github.com/user-attachments/assets/5dcfe117-2671-4ebd-b9db-1852981555c2)
