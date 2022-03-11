### Criando uma lista array e printando números (  unidimensional ) 
       Código: 
                 import numpy as np                                            import numpy as np
                                                                      
                  números = np.array([2,9,5,6,7,11],)                          números = np.array([2,9,5,6,7,11],)
                                                                       
                   print(números[3]) ou print(números[4]-1)                    print(números[-1])
                           `Resposta: 6                                              Resposta: 11
### Criando uma lista array e printando os números ( Bidimensional )

     Código : 
               import numpy as np                                         import numpy as np     

               númerosM = np.array([[1,3,5],[2,4,6],[3,5,7]],)             númerosM = np.array([[1,3,5],[2,4,6],[3,5,7]],)

                                                                             
                print(númerosM)                                             print(númerosM[1,2])
                                  Resposta: [[1 3 5]                                                 Resposta: 6 
                                             [2 4 6]
                                             [3 5 7]]


### Criando uma lista array e printando os números ( tridimensional  )
      
          Código: 
                  # array 2 x 3 x 3
                   import numpy as np

                   cubo = np.array([[[2,3,4],[9,8,1],[5,7,3]],[[4,9,4],[6,5,5],[1,6,1]]])

                   print('Array Tridimensional:\n',cubo)
                   print('\nO item que está na posição 1,2,0 é o :',cubo[1,2,0])
                   print('\nO array cubo tem:',cubo.ndim,'dimensões')   
                   print('\nO array tem tamanho:',cubo.shape)
                   print('\nO array cubo tem um total de:',cubo.size,'elementos')           

              Resposta:
                        Array Tridimensional:
                                             [[[2 3 4]
                                              [9 8 1]
                                              [5 7 3]]

                                             [[4 9 4]
                                              [6 5 5]
                                              [1 6 1]]] 

                      O Numero que está na posição 1,2,0 é o : 1

                      O array cubo tem: 3 dimensões
                      
                      O array tem tamanho: (2, 3, 3)
                   
                      O array cubo tem um total de: 18 elementos

###  Criar e preencher arrays com valores aleatórios
                       
                Codigo:
                          import numpy as np
                     # Array de 10 elementos entre 0 e 1:
                a = np.random.rand(10)
                print(a)
                        Resposta:
                  [0.27145332 0.25279088 0.24676101 0.12255998 0.61735364 0.19701027
                   0.7649648  0.23197641 0.61356062 0.00842124]
        

                     # Array bidimensional 4x5 com numeros inteiros aleatorios entre 1 e 30:

                                  import numpy as np

                                  b = np.random.randint(1,31,size=(4,5))
                                  print(b)

                                     [[18  7 21 28 19]
                                      [20  4  3 30 30]
                                      [ 9  7 20 12 12]
                                      [21 15 14 28 26]]
### Operações envolvendo Arrays Numpy
               
               
   
    