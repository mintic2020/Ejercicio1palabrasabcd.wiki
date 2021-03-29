Welcome to the Ejercicio1palabrasabcd wiki!
def Solucion1(cadena):
  tamaño = len(cadena)
  counter = 0
  for i in range(tamaño-3):
    if set(cadena[i:i+4]) == {"a","c","b","d"}:
      #print(cadena[i:i+4])
      counter += 1
  print(counter)
cadena = input("Ingrese la cadena: ")
Solucion1(cadena)