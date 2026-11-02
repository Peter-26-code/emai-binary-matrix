# emai-binary-matrix
The Emai Binary Matrix: Digitizing a Thread-Connected Indigenous Algorithmic Hardware System
1. Project Summary (Elevator Pitch)
This project will develop an open-source, digital simulation and algorithmic code library based on the traditional "wager" artifact of the Emai tribe in Edo State, Nigeria. The physical system functions as a modular computational asset: it consists of four distinct columns (A, B, C, D) connected by a structural thread connector, where each individual column holds an ordered set of four binary units (zeros and ones) representing one of 16 named baseline configurations. When the system is cast, it evaluates 8 specific directional pairings using cross-column permutation logic. Starting from the right (DA, DC, CB, BA) and then from the left (AD, AB, BC, CD), these pairs generate 8 combined outcomes that resolve into a comprehensive universal state space of 256 unique meanings. We will translate this material logic into a functional Python framework, establishing a decentralized mathematical model that bridges indigenous African knowledge systems with modern bits-and-bytes computer science.
2. Approach and Specific Technology System
We are building a modular digital framework replicating the material constraints of the Emai hardware:
•	The Named Columnar Data Schema: We map the 16 distinct traditional names directly into the codebase as primary configuration keys, preserving the symbolic and binary integrity of the four columns (A, B, C, D).
•	The Directional Permutation Core: The processing engine isolates the four active column states and computes combinations sequentially based on directional pathways: right-to-left pairs (DA, DC, CB, BA) followed by left-to-right pairs (AD, AB, BC, CD).
•	The Synthesis Engine: The system combines the respective names and binary states of each pair to output 8 distinct, compound diagnostic pathways, resolving the entire reading into a directed solution within the 256 universal space matrix.
•	The Open-Source Suite: The final delivery includes a documented Python package, an interactive digital interface for public interaction, and a structured data schema to preserve this indigenous computational asset permanently.
Part 2: Core Python Implementation Engine
python
import random

class EmaiWagerSystem:
    def __init__(self):
        """
        The 16 traditional baseline configurations of the Emai system.
        Mapped explicitly to their corresponding 4-bit column architectures.
        """
        self.configurations = {
            0: {"name": "OBA", "units": (0, 0, 0, 0)},
            1: {"name": "OHUN", "units": (0, 0, 0, 1)},
            2: {"name": "OGHARE", "units": (0, 0, 1, 0)},
            3: {"name": "EKAN", "units": (0, 0, 1, 1)},
            4: {"name": "OKAAN", "units": (0, 1, 0, 0)},
            5: {"name": "OGHOI", "units": (0, 1, 0, 1)},
            6: {"name": "IKHITE", "units": (0, 1, 1, 0)},
            7: {"name": "EROKHUAN", "units": (0, 1, 1, 1)},
            8: {"name": "ETE", "units": (1, 0, 0, 0)},
            9: {"name": "OGBI", "units": (1, 0, 0, 1)},
            10: {"name": "OHA-A", "units": (1, 0, 1, 0)},
            11: {"name": "AKUE", "units": (1, 0, 1, 1)},
            12: {"name": "I-IHU", "units": (1, 1, 0, 0)},
            13: {"name": "ETUE", "units": (1, 1, 0, 1)},
            14: {"name": "OSE", "units": (1, 1, 1, 0)},
            15: {"name": "ODI", "units": (1, 1, 1, 1)}
        }
        
    def cast_columns(self):
        """
        Simulates casting the four thread-connected physical columns (A, B, C, D).
        Casting provides equal-opportunity randomization for each binary bit state.
        """
        matrix = {
            "A": self.configurations[random.randint(0, 15)],
            "B": self.configurations[random.randint(0, 15)],
            "C": self.configurations[random.randint(0, 15)],
            "D": self.configurations[random.randint(0, 15)]
        }
        return matrix

    def process_wager_logic(self, matrix):
        """
        Processes columns A, B, C, D using the explicit bidirectional Emai permutation rules.
        Right-to-Left Crossings: DA, DC, CB, BA
        Left-to-Right Crossings: AD, AB, BC, CD
        """
        # Exact structural permutation pathway specified by the Emai methodology
        pairing_orders = [
            ("D", "A"), ("D", "C"), ("C", "B"), ("B", "A"), # Directional Right
            ("A", "D"), ("A", "B"), ("B", "C"), ("C", "D")  # Directional Left
        ]
        
        directed_solutions = []
        
        for first, second in pairing_orders:
            col_first = matrix[first]
            col_second = matrix[second]
            
            # Combine the individual baseline configuration names to yield the compound meaning key
            combined_name = f"{col_first['name']} × {col_second['name']}"
            combined_units = (col_first['units'], col_second['units'])
            
            directed_solutions.append({
                "pair_pathway": f"{first}➔{second}",
                "meaning_key": combined_name,
                "binary_state": combined_units
            })
            
        return directed_solutions


