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

                   cubo = np.array([[[0,0,0],[1,1,1],[2,2,2]],[[4,4,4],[5,5,5],[6,6,6]]])

                   print('Array Tridimensional:\n',cubo)

                                  Resposta:
                        Array Tridimensional:
                                             [[[2 3 4]
                                              [9 8 1]
                                              [5 7 3]]

                                             [[4 9 4]
                                              [6 5 5]
                                              [1 6 1]]]

###  Criar e preencher arrays com valores específicos e aleatórios

   
                       