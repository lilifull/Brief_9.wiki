Pour pouvoir utiliser les fichiers de ce tutoriel, vous avez besoin d'installer Python, Jupyter et des librairies de Data Science.

Deux façons de le faire : 
1) soit vous avez déjà installé Python, vous aurez besoin d'installer le notebook Jupyter, ainsi que les librairies.
2) soit vous n'avez jamais installé Python, il existe une solution qui installera directement Python, toutes les librairies nécessaires, ainsi que le notebook Jupyter.

# 1) Vous avez python

### Installation de Jupyter

Pour pouvoir lire les fichiers **.ipynb** de ce tutoriel, il est nécessaire d'installer Jupyter Notebook.

Assurez-vous que le programme pip est installé sur votre ordinateur. 
Pour cela, tapez tout simplement pip dans une console. 
Normalement, le programme pip s'est installé en même temps que Python.

Tapez ensuite ces lignes de code l'une après l'autre :
**python -m pip install --upgrade pip**    
**python -m pip install jupyter**

Pour vérifier si l'installation s'est bien déroulée, tapez dans votre console la commande suivante :
**jupyter notebook**

Un redémarrage de votre ordinateur peut parfois être requis.

### Installation des librairies de Data Science

Vous aurez aussi besoin de certaines librairies pour pouvoir exécuter le code.

Tapez ensuite ces lignes de code l'une après l'autre :
**pip install numpy**
**pip install matplotlib**
**pip install pandas**
**pip install seaborn** 
**pip install -U scikit-learn**

# 2) Vous n'avez pas python 

### Installer la totale : Python + librairies + notebook (distribution Anaconda)

Installer Anaconda sous Windows ou Mac
Téléchargez le fichier d'installation pour Windows ou MacOs, puis lancez-le en double-cliquant sur le fichier qui s'est téléchargé.

Répondez aux questions qui vous sont posées. Les options par défaut sont en général acceptables, pas besoin de les modifier. Une fois l'installation terminée, vérifiez que tout s'est bien passé en lançant le programme Jupyter.


Sources : https://openclassrooms.com/fr/courses/4452741-decouvrez-les-librairies-python-pour-la-data-science/5559646-installez-jupyter-sur-votre-propre-ordinateur