
### Definição:

-Flexbox/Flexcontainer é uma tag utilizada no CSS para alinhar conteúdos, distribuir espaços e criar layouts em um único bloco mesmo quando as dimensões desses itens é desconhecida.

-Para cria-lo basta definir a configuração "Display" para "flex".

### Propriedades:

-As propriedades do flexbox são:
* flex-direction
* flex-wrap
* flex-flow
* justify-content
* align-items
* align-content

````html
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

````