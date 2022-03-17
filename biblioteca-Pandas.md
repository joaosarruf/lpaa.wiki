

### Criando uma lista Series de compras
      
          Código: 
                 
                   import pandas as pd
 
                   lista = ['arroz', 'macarrao','presunto','frango']

                   indices = ['1','2','3','4']

                   l1 = pd.Series(lista, index = indices, name= 'Lista de Compras')

                   #Imprimir um objeto especifico da lista

                   print('O item na posicao 2 da sua lista é o:',l1['2'].capitalize())
   
                   #Imprimir numero de objetos dentro da lista

                   print('A sua',l1.name,'tem',l1.count(),'itens' )           

              Resposta:
                        1       Arroz
                        2    Macarrao
                        3    Presunto
                        4      Frango
                        Name: Lista de Compras, dtype: object
                        O item na posicao 2 da sua lista é o: Macarrao
                        A sua Lista de Compras tem 4 itens
