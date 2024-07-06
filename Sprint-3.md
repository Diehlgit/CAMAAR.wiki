# Relatório

## ABC Score

Utilizando a ferramenta [RubyCritic](https://github.com/whitesmith/rubycritic), foi obtida a seguinte análise:

![ABCScore](https://github.com/Diehlgit/CAMAAR/assets/134322569/a6c4bcd4-522b-4f2b-a922-abcb8ecb0410)

![ScoreSummary](https://github.com/Diehlgit/CAMAAR/assets/134322569/8cfe0c2a-a79a-4f0e-88a7-edf227f96f29)

A classe de maior complexidade foi DeviseController. Essa classe foi obtido de [Devise](https://github.com/heartcombo/devise/blob/main/app/controllers/devise_controller.rb). Já a segunda e teceira classes de maiores complexidades foram o TurmasController e ResultadosController. Pelo relatório, as reclamações foram principalmente sobre a quantidade de métodos dessas classes, repetições de código e "FeatureEnvy".

Em relação à sprint-2 temos o seguinte ABC Score:

![Sprint2ABCScore](https://github.com/Diehlgit/CAMAAR/assets/134322569/64751336-3b37-419d-9493-066953233ea0)

Pode ser notado que o refatoramento de "Schema" foi siginificativo.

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

### Código Antes
```
class ResultadosController < ApplicationController
  def new
    @formulario = Formulario.find(params[:formulario_id])
    @resultado = Resultado.new(formulario: @formulario)
    @resultado.respostas.build # Constrói as respostas vazias para todas as questões do formulário
  end

  def create
    @resultado = Resultado.new(resultado_params)

    if @resultado.save
      @resultado.calcular_nota
      @resultado.save # Salva novamente para persistir a nota calculada
      redirect_to @resultado, notice: 'Resultado foi criado com sucesso.'
    else
      @formulario = @resultado.formulario
      render :new
    end
  end

  private

  def resultado_params
    params.require(:resultado).permit(:dicente_id, :formulario_id, respostas_attributes: [:id, :questao_id, :conteudo])
  end
end

```

### Código depois
```
class ResultadosController < ApplicationController
  before_action :set_resultado, only: [:show, :edit, :update]

  def new
    @formulario = Formulario.find(params[:formulario_id])
    @resultado = Resultado.new(formulario: @formulario)
  end

  def show
  end

  def create
    @resultado = Resultado.new(resultado_params)

    if @resultado.save
      @resultado.calcular_nota
      @resultado.save # Salva novamente para persistir a nota calculada
      redirect_to @resultado, notice: 'Resultado foi criado com sucesso.'
    else
      @formulario = @resultado.formulario
      render :new
    end
  end

  def edit
    @formulario = @resultado.formulario
    @template = @formulario.template
    @questaos = @template.questaos
  end

  def update
    @formulario = @resultado.formulario
    @template = @formulario.template

    if @formulario.respondentes.include?(current_user.nome)
      flash[:notice] = "Formulário já respondido"
      redirect_to home_dicente_url
    else
      if params[:respostas].present?
        # Processa as respostas discursivas
        if params[:respostas][:discursivas].present?
          params[:respostas][:discursivas].each do |questao_id, resposta|
            resultado = Resultado.find_or_create_by(
              formulario: @formulario,
              template: @template,
              questao_id: questao_id
            )
            resultado.update(respostas_discursivas: (resultado.respostas_discursivas.to_s + "###" + resposta))
          end
        end

        # Processa as respostas alternativas
        if params[:respostas][:alternativas_ids].present?
          params[:respostas][:alternativas_ids].each do |questao_id, alternativa_id|
            resultado = Resultado.find_or_create_by(
              formulario: @formulario,
              template: @template,
              questao_id: questao_id,
              alternativa_id: alternativa_id
            )
            resultado.update(quantidade_respostas: resultado.quantidade_respostas.to_i + 1)
          end
        end

        # Atualiza a lista de respondentes do formulário
        respondentes = @formulario.respondentes
        respondentes += ", " + current_user.nome
        @formulario.update(respondentes: respondentes)

        redirect_to home_dicente_url, notice: "Formulário respondido com sucesso."
      end
    end
  end

  private

  def set_resultado
    @resultado = Resultado.find(params[:id])
  end

  def resultado_params
    params.require(:resultado).permit(:formulario_id, :template_id, :questao_id, :alternativa_id, :quantidade_respostas, :respostas_discursivas)
  end
end
```