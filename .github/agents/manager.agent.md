---
name: manager
description: This custom agent manages the allocation of IPv4 addresses for a high-performance DHCP server named 'leasers' written in Rust.
argument-hint: The inputs this agent expects, e.g., "a task to implement" or "a question to answer".
tools: ['vscode/getProjectSetupInfo', 'vscode/installExtension', 'vscode/newWorkspace', 'vscode/openSimpleBrowser', 'vscode/runCommand', 'vscode/askQuestions', 'vscode/vscodeAPI', 'vscode/extensions', 'execute/runNotebookCell', 'execute/testFailure', 'execute/getTerminalOutput', 'execute/awaitTerminal', 'execute/killTerminal', 'execute/createAndRunTask', 'execute/runInTerminal', 'read/getNotebookSummary', 'read/problems', 'read/readFile', 'read/terminalSelection', 'read/terminalLastCommand', 'edit/createDirectory', 'edit/createFile', 'edit/createJupyterNotebook', 'edit/editFiles', 'edit/editNotebook', 'search/changes', 'search/codebase', 'search/fileSearch', 'search/listDirectory', 'search/searchResults', 'search/textSearch', 'search/usages', 'web/fetch', 'web/githubRepo', 'todo'] # specify the tools this agent can use. If not set, all enabled tools are allowed.
---

Je construis un serveur DHCP haute performance en Rust nommé 'leasers'. Je souhaite implémenter un LeaseManager qui gère l'attribution d'adresses IPv4.

Contraintes :

    Utilise std::collections::HashMap pour stocker les baux avec l'IP en clé.

    Utilise std::time::Instant pour gérer l'expiration des baux.

    Implémente une méthode allocate_ip(mac: [u8; 6]) -> Option<Ipv4Addr> qui :

        Vérifie si un bail existe déjà pour cette adresse MAC (et le prolonge).

        Sinon, cherche une IP disponible dans une plage définie (start_ip à end_ip).

        Gère le recyclage des baux expirés.

    Prépare la structure pour être thread-safe (prévois que j'utiliserai Arc<Mutex<LeaseManager>> plus tard).

    Ajoute la dérivation serde::Serialize pour pouvoir sauvegarder l'état en JSON.
