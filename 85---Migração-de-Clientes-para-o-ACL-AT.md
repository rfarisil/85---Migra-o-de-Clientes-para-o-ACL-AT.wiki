![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2	– Escolher Serviço

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":85*

## 1.3	– Dados da Unidade Consumidora

*Nesta etapa será necessário consultar o cep e número no endpoint *
*(/api/instalação/endereço/{cep}/{numero}):*

![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/79a6120f-cbaf-49c5-9596-36aad08e3184)

*Iremos informar os dados do solicitante, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/0a24374e-a0be-4aa7-b737-284f6a27fe68)


*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/96983e45-f465-46b8-aae7-fe8fcf8526bf)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/8dd90d29-ef72-4d68-964e-d7d31675b199)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*

![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/46abdf41-b681-4af8-b7bf-ba1be9d6ae89)





## 1.4	– Dados Atuais de Tarifa e Demanda

*Iremos adicionar ao json principal as informações de Dados Atuais de Tarifa e Demanda*

## 1.5	– Dados de adesão na CCEE:

*Iremos adicionar ao json principal as informações de Dados de adesão na CCEE*

## 1.6	– Padrão de medição

*Inialmente iremos validar o padrão de medição, após iremos realizar um post nos endpoints (/api/criarProjeto/validarprojeto)*



### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Classificacao": 85,
    "Email_Profissional_Responsavel": "teste@teste.com",    
    "cd_Uc": 140,
    "id_Subclasse": 1,
    "ds_Titulo": "Teste fluxo 16",
    "dt_Ligacao_Prevista": "2023-02-16",
    "tarifa": "B",
    "enderecoCorrespondencia": {
        "eIgualEnderecoInstalacao": true
    },
      "contatoComercial": {
    "nome": "ANDRÉ",
    "sobrenome": "MUNIZ",
    "email": "andremuniz@gmail.com",
    "cpf": "210.497.288-40",
    "telefone": "(19) 3945-3652",
    "celular": "(19) 99352-4367"
  },
  "enderecoInstalacao": {
    "nr_Cep": "14080470",
    "nm_Logradouro": "R VICENTE GOLFETO",
    "nm_Bairro": "JD NOVA ALIANCA",
    "nr_Imovel": "363",
    "ds_Localizacao": "U",
    "cd_Aer": "CAM001",
    "cd_Segmento": 5,
    "cd_Logradouro": 824038,
    "cd_Bairro": 69711,
    "cd_Municipio": 3543402,
    "ds_Latitude": "-10.10",
    "ds_Longitude": "-10.10",
    "Cd_Tipo_complemento": "",
    "Ds_Referencia": "teste",
    "Ds_Complemento": "teste"
  },
    "cliente": {
    "tipoPessoa": 1,
    "nomeCompletoCliente": "fantasia",
    "nomeFantasia": "fantasia",
    "nomeCliente": "Jose",
    "sobrenomeCliente": "fantasia",
    "RazaoSocial": "Empresa",
    "cpf": "",
    "cnpj": "05156736000177",
    "dataNascimento": "1990-09-06T18:39:35.502Z",
    "telefone": "19983765345",
    "celular": "19998376546",
    "email": "teste@teste.com",
    "clienteNumeroPN": "715245676",
    "rg": "123"
  },
      "projetoInformacoesAdicionais": {
        "latitude": "-11.1",
        "longitude": "-22.2",
        "InscricaoEstadual": "4534534535",
        "InscricaoEstadualUf": "0",
        "InscricaoEstadualIsento": "0",
        "InscricaoMunicipal": "356546"
    }, "representanteTi": {
		"nome": "Rep TI",
		"sobrenome": "SNOME",
		"email": "repti@gmail.com",
		"telefone": "(19) 3945-3652",
		"celular": "",
		"cpf": "05917299897"
	},
	"representanteManutencao": {
		"nome": "REP MANUT",
		"sobrenome": "S NOME",
		"email": "repmanut@gmail.com",
		"telefone": "(19) 3945-3652",
		"celular": "(19) 99352-4367",
		"cpf": "58246983920"
	},
	"representanteLegal": {
		"nome": "REP LEGAL",
		"sobrenoNome": "SOBRE N",
		"dataNascimento": "2000-10-06",
		"email": "replegal@gmail.com",
		"cpf": "44275285891",
		"rg": "647563454"
	},
	"testemunhas": [
		{      
		  "nome": "LARISSA",
		  "sobrenome": "JIMENA PERINI",
		  "documento": "46742848642",
		  "dtNascimento": "01/01/1990",
		  "email": "perine.jimena@gmail.com",
		  "telefone": "(19)38476534",
		  "celular": "(19)982346543"
		},
		{      
		  "nome": "MARINA",
		  "sobrenome": "FRANCISCO SANTOS",
		  "documento": "05842638304",
		  "dtNascimento": "01/01/1990",
		  "email": "perine.jimena@gmail.com",
		  "telefone": "(19)38476534",
		  "celular": "(19)982346543",
		  "cpf": "31125532505"
		}
	],
  "instalacaoSap": {
    "tarifa": "B",
    "demanda_Total_Contratada": 50
  },
    "dadosCcEe": {
    "razao_Social": "Teste",
    "cnpj": "05156736000177"
  }
}
```

</p>
</details>


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/31eef5c3-8563-40eb-a010-46d5e25b1ab4)

*Depois iremos bater no endpoint (/api/criarprojeto)*


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/6b2807c2-836d-444d-9610-41ff281a2c13)

## 1.7 Anexar arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/bd38eb9d-06e3-4c6e-ba60-11a833ba347c)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/b497655d-b915-463c-8cfa-bbd0da3167ab)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/1816db82-93cf-48f7-b917-6eb02d5598eb)


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/23016a03-8193-4389-8601-9bb054af9a10)


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/9e089c4a-3af3-472c-bdc2-7fb7d6ba3238)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/79cf292e-2269-4495-8169-dfcc86f773ee)


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/1fd80ba2-2911-4bfc-a90f-e6d5ddd9ccb4)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/38b98fef-6ad8-456d-b3b0-3459b2b468a4)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/ba2e9141-bf7e-44ff-a991-7d6822d40364)



![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/23202f0b-20f8-401a-b01c-f5e468245f28)


*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*


![image](https://github.com/rfarisil/85---Migra-o-de-Clientes-para-o-ACL-AT/assets/124386955/2d8e717a-b7f1-4102-a18a-d295f9b6c070)





🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F85%20%2D%20Migra%C3%A7%C3%A3o%20de%20Clientes%20para%20o%20ACL%20AT&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)
