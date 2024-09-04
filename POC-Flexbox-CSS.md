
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
div>div{
    background-color: #6d1c8d;
    border-style: solid;
    width: 100px;
    margin: 10px;
    text-align: center;
    line-height: 75px;
    font-size: 30px;
}

h1{
    display: flex;
    justify-content: center;
}
.column{
    height: 300px;
    border-style: solid;
    display: flex;
    flex-direction: column;
}
.colreverse{
    height: 300px;
    border-style: solid;
    display: flex;
    flex-direction: column-reverse;
}
.row{
    height: 100px;
    border-style: solid;
    display: flex;
    flex-direction: row;
}
.rowreverse{
    height: 100px;
    border-style: solid;
    display: flex;
    flex-direction: row-reverse;
}
.wrap{
    height: 150px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
}
.nowrap{
    height: 150px;
    border-style: solid;
    display: flex;
    flex-wrap: nowrap;
}
.wrapreverse{
    height: 150px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap-reverse;
}
.justify-content-center{
    height: 150px;
    border-style: solid;
    display: flex;
    justify-content: center;
}
.justify-content-start{
    height: 150px;
    border-style: solid;
    display: flex;
    justify-content: flex-start;
}
.justify-content-end{
    height: 400px;
    border-style: solid;
    display: flex;
    justify-content: flex-end;
}
.justify-content-arround{
    height: 150px;
    border-style: solid;
    display: flex;
    justify-content: space-arround;
}
.justify-content-between{
    height: 150px;
    border-style: solid;
    display: flex;
    justify-content: space-between;
}
.flex-flow{
    height: 150px;
    border-style: solid;
    display: flex;
    flex-flow: row wrap;
}

.align-items-stretch{
    height: 200px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    justify-content: space-around;
}

.align-items-baseline{
    height: 200px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-around;
}
.align-content-start{
    height: 200px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-content: start;
    justify-content: space-around;
}
.align-content-center{
    height: 200px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-content: center;
    justify-content: space-around;
}
.align-content-end{
    height: 200px;
    border-style: solid;
    display: flex;
    flex-wrap: wrap;
    align-content: end;
    justify-content: space-around;
}

  
</style>
</head>
<body>

<h1>Exemplo de flexbox:</h1>

<h1>Flex Direction</h1>
    <h2>Column</h2>
    <div class="column">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Column Reverse</h2>
    <div class="colreverse">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Row</h2>
    <div class="row">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Row-Reverse</h2>
    <div class="rowreverse">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h1>Flex-Wrap</h1>
    <h2>Wrap</h2>
    <div class="wrap">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
    <h2>Nowrap</h2>
    <div class="nowrap">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
    <h2>Wrap-Reverse</h2>
    <div class="wrapreverse">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
<h1>Flex Flow</h1>
    <h2>Row Wrap</h2>
    <div class="flex-flow">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
<h1>Justify Content</h1>
    <h2>Center</h2>
    <div class="justify-content-center">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Flex-Start</h2>
    <div class="justify-content-start">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Flex-End</h2>
    <div class="justify-content-end">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Arround</h2>
    <div class="justify-content-arround">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>
    <h2>Between</h2>
    <div class="justify-content-between">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
    </div>

<h1>Align-Items</h1>
    <h2>Stretch</h2>
    <div class="align-items-stretch">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
    <h2>Stretch</h2>
    <div class="align-items-baseline">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>

<h1>Align-Content</h1>
    <h2>Flex-Start</h2>
    <div class="align-content-start">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
    <h2>Center</h2>
    <div class="align-content-center">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
    <h2>Flex-End</h2>
    <div class="align-content-end">
        <div>1</div>
        <div>2</div>
        <div>3</div>  
        <div>4</div>
        <div>5</div>
        <div>6</div>  
    </div>
</body>
</html>

```
https://github.com/JuCastro01/WebMobile/blob/main/ExemploFlexbox.html

### Resultado:

![image](https://github.com/user-attachments/assets/c34f6cbd-bd7a-42a2-90ec-e35f5c2f0a67)

