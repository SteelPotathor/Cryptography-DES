![made-with-java](https://img.shields.io/badge/Made%20with-Java-orange?style=flat-square&logo=java)

<h1 align="center"> 🔐 Cryptography DES </h1>
<h3 align="center"> Third Year Java Project - DES & Triple DES from scratch </h3>
<h5 align="center"> Project Assignment - <a href="https://www.univ-jfc.fr/">Champollion University</a> (Semester 5, Networks course, 2023) </h5>

<div align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+" />
  <img src="https://img.shields.io/badge/UI-Swing-blue?style=for-the-badge" alt="Swing" />
  <img src="https://img.shields.io/badge/Dependencies-None-25A162?style=for-the-badge" alt="No dependencies" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
</div>

<!-- TABLE OF CONTENTS -->
<h2 id="table-of-contents"> :book: Table of Contents </h2>

<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project"> ➤ About The Project</a></li>
    <li><a href="#features"> ➤ Features</a></li>
    <li><a href="#getting-started"> ➤ Getting Started</a></li>
    <li><a href="#how-it-works"> ➤ How It Works</a></li>
    <li><a href="#tests"> ➤ Tests</a></li>
    <li><a href="#structure"> ➤ Project Structure</a></li>
    <li><a href="#limitations"> ➤ Known Limitations</a></li>
    <li><a href="#credits"> ➤ Credits</a></li>
  </ol>
</details>

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- ABOUT THE PROJECT -->
<h2 id="about-the-project"> :pencil: About The Project</h2>

<p align="justify">
The goal of this project was to rebuild the <strong>DES</strong> (Data Encryption Standard) block cipher by hand,
without any cryptography library, then to chain it into a <strong>Triple DES</strong> and use it to encrypt and
decrypt text files from a small graphical interface.
</p>

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- FEATURES -->
<h2 id="features"> :star2: Features</h2>

- 🔑 **Key schedule**: a random 64-bit master key, permuted (PC1), split and rotated to build the 16 round keys (PC2).
- 🔁 **16-round Feistel network**: initial permutation, expansion, S-boxes, permutation P and final permutation.
- 🧱 **Triple DES**: three independent DES instances applied one after the other.
- 🖥️ **Swing interface**: pick a `.txt` file to encrypt it into `<name>_crypte.txt`, or pick an encrypted file to
  decrypt it into `<name>_decrypte.txt`.
- 📚 **Documented code**: every method has a JavaDoc comment with its preconditions and exceptions.

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- GETTING STARTED -->
<h2 id="getting-started"> 🚀 Getting Started</h2>

<table>
  <tr>
    <th>Requirement</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>JDK</td>
    <td>17 or newer (tested with OpenJDK 20)</td>
  </tr>
  <tr>
    <td>Libraries</td>
    <td>None: plain Java and Swing</td>
  </tr>
</table>

```bash
git clone https://github.com/SteelPotathor/Cryptography-DES.git
cd Cryptography-DES
javac -encoding UTF-8 -d out *.java
java -cp out GUI
```

> [!TIP]
> Encrypt and decrypt during the **same session**: the keys are generated at start-up (see
> <a href="#limitations">Known Limitations</a>).

The JavaDoc can be generated with `javadoc -encoding UTF-8 -d doc *.java`.

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- HOW IT WORKS -->
<h2 id="how-it-works"> ⚙️ How It Works</h2>

1. The text is turned into bits (8 per character) and padded with zeros to a multiple of 64 bits.
2. Each 64-bit block goes through the initial permutation and is split into two 32-bit halves `G` and `D`.
3. For each of the 16 rounds: `G, D = D, G xor F(K_i, D)`, where `F` expands `D` to 48 bits, mixes it with the round
   key, replaces each 6-bit group with 4 bits from an S-box and permutes the result.
4. The halves are joined back and the final permutation (inverse of the initial one) gives the encrypted block.

Decryption runs the same network with the round keys in reverse order. Triple DES encrypts with `DES1`, then `DES2`,
then `DES3`, and decrypts in the opposite order.

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- TESTS -->
<h2 id="tests"> 🧪 Tests</h2>

```bash
java -cp out TestDes
```

`TestDes` checks the error cases, then every building block on 1000 random inputs: text ↔ bits conversion,
permutation and its inverse, block splitting and joining, left rotation, xor, the S-box lookup and a full
encryption ↔ decryption round trip. It runs in a few seconds.

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- STRUCTURE -->
<h2 id="structure"> 🏗️ Project Structure</h2>

```
Cryptography-DES
├── DES.java          the DES algorithm: tables, key schedule, Feistel rounds, encrypt / decrypt
├── TripleDES.java    three chained DES instances
├── GUI.java          Swing window to encrypt / decrypt .txt files (entry point)
└── TestDes.java      test program for every method of DES
```

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- LIMITATIONS -->
<h2 id="limitations"> :warning: Known Limitations</h2>

- **Educational project, not for real security**: DES has been broken for decades, and bits are stored as `int`
  arrays for readability, not speed.
- The keys are random at each start and never saved: a file can only be decrypted by the session that encrypted it.
- Each round uses the S-box of its round number (`round % 8`) for the eight groups, where standard DES uses one
  S-box per group: the output is not compatible with other DES implementations.
- Triple DES re-encodes each intermediate result as text, so the encrypted file is much bigger than the original.

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<!-- CREDITS -->
<h2 id="credits"> :scroll: Credits</h2>

*   **<a href="https://github.com/SteelPotathor">SteelPotathor</a>**

Released under the [MIT License](LICENSE).

[![GitHub Badge](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SteelPotathor)
