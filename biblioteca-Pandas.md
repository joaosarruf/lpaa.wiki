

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

### Criando uma lista Series de nota de alunos
     
           Código: 
                      import pandas as pd

                      notasDeAlunosA = pd.Series([5.07,7.8,3.2,8.9,6.009,8.95,7.75,1.09,9.89,9.99,1.12,4.5,4.78,7.88])


                      #Calcular media dos valores da lista
                      print('\nA media da sala foi:',round(notasDeAlunosA.mean(),2))
      
                      #Imprimir o numero mais alto da lista(neste caso a maior nota)      
                      print('A maior nota da sala foi:',round(notasDeAlunosA.max(),2))

                      #Imprimir todos os dados de uma unica vez:
                      print('\n',round(notasDeAlunosA.describe(),3),'\n')

                      # situacao hipotetica aonde cada aluno recebeu 2 pontas na nota. Nesse caso seria impressa a nota antiga e a nova
                      print('Tabela das notas antes e depois do acrescimo dos 2 pontos:\n')
                      for item in notasDeAlunosA:
    
                          print(item,'--> ',round(item + 2,2))


                       Resposta: 
                                 
                                 A media da sala foi: 6.21
                                 A maior nota da sala foi: 9.99

                                  count    14.000
                                 mean      6.209
                                 std       3.010
                                 min       1.090
                                 25%       4.570
                                 50%       6.880
                                 75%       8.645
                                 max       9.990
                                 dtype: float64 

                                 Tabela das notas antes e depois do acrescimo dos 2 pontos:

                                 5.07 -->  7.07
                                 7.8 -->  9.8
                                 3.2 -->  5.2
                                 8.9 -->  10.9
                                 6.009 -->  8.01
                                 8.95 -->  10.95
                                 7.75 -->  9.75
                                 1.09 -->  3.09
                                 9.89 -->  11.89
                                 9.99 -->  11.99
                                 1.12 -->  3.12
                                 4.5 -->  6.5
                                 4.78 -->  6.78
                                 7.88 -->  9.88

### Criando uma lista DataFrame 

           Codigo:
                      # Lista com as paises ganhadores da copa do mundo 
                          # A lista informa o pais ganhador e  o ano de vitoria
    
                      import pandas as pd

                      worldcup_data ={ 
                          'Seleçao': ['Uruguai', 'Itália', 'Itália', 'Alemanha', 'Brasil', 'Brasil', 
                                      'Inglaterra','Brasil','Alemanha', 'Argentina', 'Itália', 'Argentina','Alemanha','Brasil', 'França','Brasil',                                                                                                                                                                                                       
                                     'Itália', 'Espanha','Alemanha','França',],
                                     'Ano':[1930,1934,1938,1954,1958,1962,1966,1970,1974,1978,1982, 1986,1990,1994,1998,2002,2006,2010,2014,2018]
                                     }

                      indice = ['*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*','*'] 
                      # Nao consegui fazer uma maneira que ele  preenchesse sozinho todo o indice com o mesmo digito

    
                      wc = pd.DataFrame(worldcup_data, index = indice)

                      #print('\nLista das Nações Campeãs e os anos de vitoria\n')
                      #print(wc)
    
    
                      groups_wc = wc.groupby('Seleçao')   
 
                      for seleçao, group in groups_wc:
                           print('----{}----'.format(seleçao))
                           print(group)
                           print('')
                                 


 