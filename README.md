# TP1-R-seau-de-neurone---McCulloch-Pitts
class McCullochPitts:

    def neurone(self, entrees, poids, seuil):
        somme = 0
        for i in range(len(entrees)):
            somme = somme + entrees[i] * poids[i]
        if somme >= seuil:
            return 1
        else:
            return 0

    def et(self, a, b):
        return self.neurone([a, b], [1, 1], 2)

    def ou(self, a, b):
        return self.neurone([a, b], [1, 1], 1)

    def non(self, a):
        return self.neurone([a], [-1], 0)


mp = McCullochPitts()

print("ET :")
for a in [0, 1]:
    for b in [0, 1]:
        print(a, b, "->", mp.et(a, b))

print("OU :")
for a in [0, 1]:
    for b in [0, 1]:
        print(a, b, "->", mp.ou(a, b))

print("NON :")
for a in [0, 1]:
    print(a, "->", mp.non(a))
