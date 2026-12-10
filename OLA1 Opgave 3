#Opgave 3

#Opgave 3.1

#Funtkion som kaster 25.000 terninger og beregner andelen som bliver fem.

Femere <- function() {
  Terninger25000 <- sample(1:6, 25000, replace = TRUE)
  Antal <- sum(Terninger25000==5)
  Andel <- Antal/25000
  c(Antal,Andel)
}

Femere()


#Opgave 3.2

#Definer en funktion som kaster med seks terninger.

SeksTerninger <- function () {
  die <- 1:6
  dice <- sample(die, size = 6, replace = TRUE)
  sum(dice)
}

#Definer en funktion som kaster de 6 terninger 10000 gange, og giver et output i barplot

sekstusind <- replicate(10000, SeksTerninger())

barplot(table(sekstusind),
        main = "Sum af seks terninger - 10.000 kast",
        xlab = "Sum",
        ylab = "Antal")

#Opgave 3.3

#Kopi af 3.2, dog med 1 mio, replikationer

enmillion <- replicate(1000000, SeksTerninger())

barplot(table(enmillion),
        main = "Sum af seks terninger - 1.000.000 kast",
        xlab = "Sum",
        ylab = "Antal")

#Opgave 3.4 
Matrix1 <- function() {
  FastRække <- 2:6
  TilfældigRække <- sample(c(1, 2, 3, 5, 6))
  cbind(FastRække, TilfældigRække)
}

Matrix1()

#Overstående er opdelt, understående er en funktion så man får et nyt hver gang.
