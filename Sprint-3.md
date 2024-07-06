# Integrantes
* Arthur Diehl Barroso - 221029991
* Guilherme da Rocha Cunha- 221030007
* Guilherme Nonato da Silva - 221002020
* Lucas Teixeira de Souza - 221017041

# Relatório

## ABC Score

Utilizando a ferramenta [RubyCritic](https://github.com/whitesmith/rubycritic), foi obtida a seguinte análise:

![ABCScore](https://github.com/Diehlgit/CAMAAR/assets/134322569/a6c4bcd4-522b-4f2b-a922-abcb8ecb0410)

![ScoreSummary](https://github.com/Diehlgit/CAMAAR/assets/134322569/8cfe0c2a-a79a-4f0e-88a7-edf227f96f29)

A classe de maior complexidade foi DeviseController. Essa classe foi obtido de [Devise](https://github.com/heartcombo/devise/blob/main/app/controllers/devise_controller.rb). Já a segunda e teceira classes de maiores complexidades foram o TurmasController e ResultadosController. Pelo relatório, as reclamações foram principalmente sobre a quantidade de métodos dessas classes, repetições de código e "FeatureEnvy".

Em relação à sprint-2 temos o seguinte ABC Score:

![Sprint2ABCScore](https://github.com/Diehlgit/CAMAAR/assets/109252470/8b35187f-c27d-46f6-b61a-e3728821b62a)

## RDoc

De acordo com o RDoc, essa é a taxa de documentação do código:

![RDoc](https://github.com/Diehlgit/CAMAAR/assets/134322569/e8d9a0b6-07fb-472b-adab-26d8845325c0)

## Refatorações
|Nome|ABC Score antes|Complexity/Method antes|ABC Score depois|Complexity/Method depois|
|---|:---:|:---:|:---:|:---:|
|ResultadosController|A|6.7|C|14.4|
|TurmasController|C|10.0|C|10.4|
|DisciplinasController|B|5.5|B|5.6|
|FormulariosController|A|5.2|A|3.8|
|PagesController|A|17.0|A|14.6|
|SessionsController|A|7.9|A|10.2|
|TemplatesController|A|4.2|A|4.5|
