gcc -pthread -o Lancementsimulation LancementSimulation.c
./Lancementsimulation p 1 10 sortie1.txt sortie1.txt
./Lancementsimulation q 1 10 sortie1.txt sortie1.txt
./Lancementsimulation q 2 10 sortie1.txt sortie2.txt
./Lancementsimulation q 3 10 sortie2.txt sortie3.txt
./Lancementsimulation f 1 10 sortie3.txt sortie4.txt

p = practise
q = qualif (1-2-3)
f = finale