# Merge Monitor

Η δουλεία του github action ("Merge Monitor") είναι να αποτρέπει την επεξεργασία σε αρχεία που δεν πρέπει να γίνονται αλλαγές, με βάση τον ονόματων των αρχείων που βρίσκονται στο .lockedFiles

### Αρχιτεκτονική 
```bash
.github/
├── actions/
│   └── check-sensitive-files/
│       ├── Dockerfile            # Φτιάχνει το περιβάλλον για το action
│       ├── action.yml            # Ορίζει τι κάνει το action και πώς εκτελείται
│       └── check.py              # Το script που κάνει τον έλεγχο
└── workflows/
    └── pr-check.yml              # Το workflow που τρέχει το action σε κάθε PR

.lockedFiles                      # Λίστα με αρχεία που δεν πρέπει να τροποποιηθούν
```

### Workflow
Ένα workflow είναι μια αυτοματοποιημένη διαδικασία που μπορεί να εκτελεί μία ή περισσότερες ενέργειες — όπως ελέγχους, δοκιμές ή ενημερώσεις — κάθε φορά που συμβαίνει κάτι, π.χ. ανοίγει ένα pull request ή γίνεται push κώδικα.

Το αρχείο pr-check.yml είναι ένα GitHub Workflow, δηλαδή κάθε φορά που κάποιος ανοίγει pull request τρέχει το github action

- More [About-workflows](https://docs.github.com/en/actions/writing-workflows/about-workflows)

### Docker
Χρησιμοποιούμε Docker στο Action γιατί το GitHub δεν υποστηρίζει άμεσα Python actions όπως κάνει με JavaScript. 

Πάντως με το Docker έχουμε το μεγάλο πλεονέκτημα ότι το GitHub Action τρέχει πάντα με τον ίδιο τρόπο, όποιος κι αν το εκτελέσει ή όπου κι αν τρέξει. Όλα τα πακέτα και οι εξαρτήσεις είναι “πακεταρισμένα” μέσα στο container, οπότε δεν εξαρτόμαστε από τίποτα εξωτερικό. Με αυτό τον τρόπο, το action είναι πιο σταθερό και δεν πρόκειται να σπάσει ξαφνικά επειδή κάποιος άλλαξε κάτι στο περιβάλλον ή στον κώδικα.

- More about [Docker](https://www.docker.com/)
- More About [Creating a Docker container action](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-docker-container-action)

### Demo
### If there has been changes:
![final](https://github.com/user-attachments/assets/4def21bf-2e47-4e3b-be61-8fa396cee045)

### No changes 
![ok](https://github.com/user-attachments/assets/193c153c-23dc-4e1a-a960-feb0769b3f74)

### Using label
![withLabel](https://github.com/user-attachments/assets/562f8ff4-a6e5-4d3e-8cae-a7e0dde2d5df)