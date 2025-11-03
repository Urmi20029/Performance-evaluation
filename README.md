print("Urmi")

questions = [
    {
        "question": "1. What is the antidote for paracetamol overdose?",
        "options": ["A. Naloxone", "B. Atropine", "C. N-acetylcysteine", "D. Flumazenil"],
        "answer": "C"
    },
    {
        "question": "2. Which organ is primarily affected by aminoglycosides toxicity?",
        "options": ["A. Liver", "B. Kidney", "C. Heart", "D. Pancreas"],
        "answer": "B"
    },
    {
        "question": "3. What class of drug is omeprazole?",
        "options": ["A. H2 blocker", "B. Proton pump inhibitor", "C. Antacid", "D. NSAID"],
        "answer": "B"
    },
    {
        "question": "4. Which of the following is a beta-lactam antibiotic?",
        "options": ["A. Vancomycin", "B. Ciprofloxacin", "C. Penicillin", "D. Doxycycline"],
        "answer": "C"
    },
    {
        "question": "5. Warfarin acts as an anticoagulant by inhibiting?",
        "options": ["A. Vitamin K epoxide reductase", "B. Platelet aggregation", "C. Fibrin", "D. Factor XII"],
        "answer": "A"
    },
    {
        "question": "6. The bioavailability of a drug is defined as:",
        "options": [
            "A. The fraction of drug excreted unchanged",
            "B. The fraction of drug reaching systemic circulation",
            "C. The amount of drug bound to plasma proteins",
            "D. The rate of drug metabolism"
        ],
        "answer": "B"
    },
    {
        "question": "7. Which insulin is rapid-acting?",
        "options": ["A. NPH", "B. Glargine", "C. Lispro", "D. Detemir"],
        "answer": "C"
    },
    {
        "question": "8. Which of the following is NOT a side effect of corticosteroids?",
        "options": ["A. Hyperglycemia", "B. Osteoporosis", "C. Weight loss", "D. Immunosuppression"],
        "answer": "C"
    },
    {
        "question": "9. Which drug is used in tuberculosis treatment?",
        "options": ["A. Rifampicin", "B. Ciprofloxacin", "C. Azithromycin", "D. Amoxicillin"],
        "answer": "A"
    },
    {
        "question": "10. Digoxin toxicity is enhanced by:",
        "options": ["A. Hyperkalemia", "B. Hypokalemia", "C. Hypernatremia", "D. Hypercalcemia"],
        "answer": "B"
    },
    {
        "question": "11. The half-life of a drug is:",
        "options": [
            "A. Time to reach peak plasma level",
            "B. Time for drug to be eliminated",
            "C. Time for plasma concentration to reduce by 50%",
            "D. Time for onset of action"
        ],
        "answer": "C"
    },
    {
        "question": "12. Which of the following is an example of an NSAID?",
        "options": ["A. Paracetamol", "B. Ibuprofen", "C. Omeprazole", "D. Cetirizine"],
        "answer": "B"
    },
    {
        "question": "13. Which vitamin is involved in clotting?",
        "options": ["A. Vitamin C", "B. Vitamin K", "C. Vitamin A", "D. Vitamin D"],
        "answer": "B"
    },
    {
        "question": "14. What is the mechanism of action of statins?",
        "options": [
            "A. Inhibit angiotensin-converting enzyme",
            "B. Inhibit HMG-CoA reductase",
            "C. Inhibit prostaglandin synthesis",
            "D. Block beta receptors"
        ],
        "answer": "B"
    },
    {
        "question": "15. Which antibiotic is safe during pregnancy?",
        "options": ["A. Tetracycline", "B. Ciprofloxacin", "C. Amoxicillin", "D. Doxycycline"],
        "answer": "C"
    },
    {
        "question": "16. A black box warning indicates:",
        "options": [
            "A. Over-the-counter status",
            "B. Severe or life-threatening risk",
            "C. Expiry of drug",
            "D. Need for refrigeration"
        ],
        "answer": "B"
    },
    {
        "question": "17. Metformin is used to treat:",
        "options": ["A. Type 1 diabetes", "B. Type 2 diabetes", "C. Hypertension", "D. Hypoglycemia"],
        "answer": "B"
    },
    {
        "question": "18. Which of the following is an antipsychotic drug?",
        "options": ["A. Diazepam", "B. Risperidone", "C. Amitriptyline", "D. Loratadine"],
        "answer": "B"
    },
    {
        "question": "19. Furosemide is a:",
        "options": ["A. Beta-blocker", "B. Diuretic", "C. Antihistamine", "D. Antidepressant"],
        "answer": "B"
    },
    {
        "question": "20. The main side effect of ACE inhibitors is:",
        "options": ["A. Cough", "B. Headache", "C. Rash", "D. Insomnia"],
        "answer": "A"
    },
    {
        "question": "21. Which is a live attenuated vaccine?",
        "options": ["A. Polio (IPV)", "B. Hepatitis B", "C. MMR", "D. DTP"],
        "answer": "C"
    },
    {
        "question": "22. Which drug is used as a bronchodilator?",
        "options": ["A. Loratadine", "B. Salbutamol", "C. Metoprolol", "D. Omeprazole"],
        "answer": "B"
    },
    {
        "question": "23. The primary use of naloxone is to reverse:",
        "options": ["A. Alcohol intoxication", "B. Benzodiazepine overdose", "C. Opioid overdose", "D. Acetaminophen toxicity"],
        "answer": "C"
    },
    {
        "question": "24. Which route of administration has 100% bioavailability?",
        "options": ["A. Oral", "B. Intramuscular", "C. Subcutaneous", "D. Intravenous"],
        "answer": "D"
    },
    {
        "question": "25. Which of the following is an antiemetic?",
        "options": ["A. Ondansetron", "B. Ranitidine", "C. Simvastatin", "D. Atenolol"],
        "answer": "A"
    },
    {
        "question": "26. What is the main neurotransmitter involved in Parkinson's disease?",
        "options": ["A. Serotonin", "B. Acetylcholine", "C. Dopamine", "D. GABA"],
        "answer": "C"
    },
    {
        "question": "27. Which drug class is used to treat hyperlipidemia?",
        "options": ["A. Beta blockers", "B. Statins", "C. Diuretics", "D. ACE inhibitors"],
        "answer": "B"
    },
    {
        "question": "28. Which drug is a calcium channel blocker?",
        "options": ["A. Amlodipine", "B. Lisinopril", "C. Metoprolol", "D. Enalapril"],
        "answer": "A"
    },
    {
        "question": "29. Which of the following is a proton pump inhibitor?",
        "options": ["A. Ranitidine", "B. Pantoprazole", "C. Sucralfate", "D. Domperidone"],
        "answer": "B"
    },
    {
        "question": "30. Which electrolyte is most affected by loop diuretics?",
        "options": ["A. Sodium", "B. Calcium", "C. Potassium", "D. Magnesium"],
        "answer": "C"
    }
]

# Quiz logic
score = 0

for q in questions:
    print("\n" + q["question"])
    for opt in q["options"]:
        print(opt)
    ans = input("Your answer (A/B/C/D): ").strip().upper()
    if ans == q["answer"]:
        score += 1

# Result
percentage = (score / len(questions)) * 100

if percentage >= 90:
    performance = "Excellent"
elif percentage >= 75:
    performance = "Good"
elif percentage >= 50:
    performance = "Average"
else:
    performance = "Needs Improvement"

print("\n--- Quiz Completed! ---")
print(f"Total Score: {score} out of {len(questions)}")
print(f"Percentage: {percentage:.2f}%")
print(f"Performance: {performance}")

Urmi
1. What is the antidote for paracetamol overdose?
A. Naloxone
B. Atropine
C. N-acetylcysteine
D. Flumazenil
Your answer (A/B/C/D): A

2. Which organ is primarily affected by aminoglycosides toxicity?
A. Liver
B. Kidney
C. Heart
D. Pancreas
Your answer (A/B/C/D): B

3. What class of drug is omeprazole?
A. H2 blocker
B. Proton pump inhibitor
C. Antacid
D. NSAID
Your answer (A/B/C/D): B

4. Which of the following is a beta-lactam antibiotic?
A. Vancomycin
B. Ciprofloxacin
C. Penicillin
D. Doxycycline
Your answer (A/B/C/D): C

5. Warfarin acts as an anticoagulant by inhibiting?
A. Vitamin K epoxide reductase
B. Platelet aggregation
C. Fibrin
D. Factor XII
Your answer (A/B/C/D): B

6. The bioavailability of a drug is defined as:
A. The fraction of drug excreted unchanged
B. The fraction of drug reaching systemic circulation
C. The amount of drug bound to plasma proteins
D. The rate of drug metabolism
Your answer (A/B/C/D): B

7. Which insulin is rapid-acting?
A. NPH
B. Glargine
C. Lispro
D. Detemir
Your answer (A/B/C/D): C

8. Which of the following is NOT a side effect of corticosteroids?
A. Hyperglycemia
B. Osteoporosis
C. Weight loss
D. Immunosuppression
Your answer (A/B/C/D): D

9. Which drug is used in tuberculosis treatment?
A. Rifampicin
B. Ciprofloxacin
C. Azithromycin
D. Amoxicillin
Your answer (A/B/C/D): A

10. Digoxin toxicity is enhanced by:
A. Hyperkalemia
B. Hypokalemia
C. Hypernatremia
D. Hypercalcemia
Your answer (A/B/C/D): A

11. The half-life of a drug is:
A. Time to reach peak plasma level
B. Time for drug to be eliminated
C. Time for plasma concentration to reduce by 50%
D. Time for onset of action
Your answer (A/B/C/D): C

12. Which of the following is an example of an NSAID?
A. Paracetamol
B. Ibuprofen
C. Omeprazole
D. Cetirizine
Your answer (A/B/C/D): A

13. Which vitamin is involved in clotting?
A. Vitamin C
B. Vitamin K
C. Vitamin A
D. Vitamin D
Your answer (A/B/C/D): B

14. What is the mechanism of action of statins?
A. Inhibit angiotensin-converting enzyme
B. Inhibit HMG-CoA reductase
C. Inhibit prostaglandin synthesis
D. Block beta receptors
Your answer (A/B/C/D): B

15. Which antibiotic is safe during pregnancy?
A. Tetracycline
B. Ciprofloxacin
C. Amoxicillin
D. Doxycycline
Your answer (A/B/C/D): D

16. A black box warning indicates:
A. Over-the-counter status
B. Severe or life-threatening risk
C. Expiry of drug
D. Need for refrigeration
Your answer (A/B/C/D): B

17. Metformin is used to treat:
A. Type 1 diabetes
B. Type 2 diabetes
C. Hypertension
D. Hypoglycemia
Your answer (A/B/C/D): B

18. Which of the following is an antipsychotic drug?
A. Diazepam
B. Risperidone
C. Amitriptyline
D. Loratadine
Your answer (A/B/C/D): C

19. Furosemide is a:
A. Beta-blocker
B. Diuretic
C. Antihistamine
D. Antidepressant
Your answer (A/B/C/D): B

20. The main side effect of ACE inhibitors is:
A. Cough
B. Headache
C. Rash
D. Insomnia
Your answer (A/B/C/D): D

21. Which is a live attenuated vaccine?
A. Polio (IPV)
B. Hepatitis B
C. MMR
D. DTP
Your answer (A/B/C/D): B

22. Which drug is used as a bronchodilator?
A. Loratadine
B. Salbutamol
C. Metoprolol
D. Omeprazole
Your answer (A/B/C/D): B

23. The primary use of naloxone is to reverse:
A. Alcohol intoxication
B. Benzodiazepine overdose
C. Opioid overdose
D. Acetaminophen toxicity
Your answer (A/B/C/D): D

24. Which route of administration has 100% bioavailability?
A. Oral
B. Intramuscular
C. Subcutaneous
D. Intravenous
Your answer (A/B/C/D): D

25. Which of the following is an antiemetic?
A. Ondansetron
B. Ranitidine
C. Simvastatin
D. Atenolol
Your answer (A/B/C/D): A

26. What is the main neurotransmitter involved in Parkinson's disease?
A. Serotonin
B. Acetylcholine
C. Dopamine
D. GABA
Your answer (A/B/C/D): 

27. Which drug class is used to treat hyperlipidemia?
A. Beta blockers
B. Statins
C. Diuretics
D. ACE inhibitors
Your answer (A/B/C/D): B

28. Which drug is a calcium channel blocker?
A. Amlodipine
B. Lisinopril
C. Metoprolol
D. Enalapril
Your answer (A/B/C/D): B

29. Which of the following is a proton pump inhibitor?
A. Ranitidine
B. Pantoprazole
C. Sucralfate
D. Domperidone
Your answer (A/B/C/D): B

30. Which electrolyte is most affected by loop diuretics?
A. Sodium
B. Calcium
C. Potassium
D. Magnesium
Your answer (A/B/C/D): C

--- Quiz Completed! ---
Total Score: 18 out of 30
Percentage: 60.00%
Performance: Average

Process finished with exit code 0tput
