# Barra de Pesquisa

![image](https://github.com/GustavoArielRos/aluno-mvc-com-sqlserver/assets/101509337/4fab6469-13d8-4b8c-b05a-d590b99c08f0)

![image](https://github.com/GustavoArielRos/aluno-mvc-com-sqlserver/assets/101509337/a2cf166e-659c-407b-8cb1-ce23f5eb11d3)

# Usar o for com select

![image](https://github.com/GustavoArielRos/aluno-mvc-com-sqlserver/assets/101509337/ad90fbc7-3491-4581-a747-0ac3a5231f18)


# Outros anotações

- o dbcontext( que é o que importa a classe que mexe com BD) ta na pasta service
- nesse db eu coloco o nome da tabela que quero criar e depois fazer o migration

- a controller TEM QUE RECEBER o context no construtor logo de início

- readonly: Este é o modificador que torna o campo _context somente leitura
-private readonly ApplicationDbContext _context;


- o parametro que a página recebe "View( aprametro)" é geralmente uma variável de dentro criada 

- no caso da imagem eu tenho que criar uma pasta na wwwroot
- na hora de mostar o html dos atributos imagem e data é um pouco diferente

- quando criar o botão não esquecer de passar o ID


- A imagem sempre ter algo diferenciado e separado para ela dos demais atributos

-no create primeiro verificamos e depois salvamos

- erro bobo , esqueci de colocar int no for

-SEMPRE LEIA O ERRO NO CONSOLE

- coloque "@" antes de operações de lógicas caso mexa na parte html

- a view vai ter  2 métodos geralmente (um que ela abre normal "view" e outra que ela abre com informações"redirectToaction")

-AddDbContext<ApplicationDbContext> isso indica que o AddDbContext(contexto do banco de dados) será configurado da forma que o ApplicationDbContext está, ou seja, vai ser configurado da forma DbContext

- model aluno ( tem o NOME do arquivo de imagem, do tipo "string")
- model aluno.Dto (tem o arquivo de imagem, do tipo "IFormFile") (basicamente o dto é o que o usuário interagem de fato)

- o Criar() usa o aluno.dto
- o Editar() usa o aluno

-"@" pode fazer a interpolação , o razor consegue detectar dessa forma

- da para fazer o select dessa forma
<div class="row mb-3">
    <label class="col-sm-4 col-form-label">Periodo</label>
    <div class="col-sm-8">
        <select class="form-select" asp-for="Periodo">
            @for(int i=1; i <= 10; i++)
            {
                <option value="@i">@i</option>
            }
        </select>
    </div>
</div>

-"um erro pequeno e bobo pode comprometer toda a aplicação"

-"IWebHostEnvironment" usado para obter o caminho raiz do conteúdo

- quando eu vou usar o edit eu pego o caminho da nova imagem(adicionando ela) e deletando o caminho da antiga imagem

- na hora do "Index" tem que a lista da tabela do banco em todos os casos de pesquisa
