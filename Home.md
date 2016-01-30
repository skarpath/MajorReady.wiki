Welcome to the MajorReady wiki!
Level 1:  
1. Choose feature (Dominant, recessive)  
	Short/Tall, Brown Eyes/Green Eyes, Black Hair/Blond Hair, No Hitchhiker's Thumb/Hitchhiker's Thumb  
2. What is the frequency of the dominant allele in your population?  
	Number from 0 to 1  
	a = in;  
3. How would you get the frequency of the recessive allele in your population?  
	Answer: 1 - Dominant Frequency  
	A = 1 - a;  
4. Using The Hardy-Weinberg Principle (p^2 + 2pq + q^2 = 1), how would you find p^2, the frequency of the AA genotype?  
	Answer:  Dominant Frequency ^2  
	AA = pow(A,2);  
5. Using The Hardy-Weinberg Principle (p^2 + 2pq + q^2 = 1), how would you find pq, the frequency of the Aa genotype?  
	Answer: 2 * Dominant Frequency * Recessive Frequency  
	Aa = 2 * A * a;  
6. Using The Hardy-Weinberg Principle (p^2 + 2pq + q^2 = 1), how would you find q^2, the frequency of the aa genotype?  
	Answer: Recessive Frequency ^2  
	aa = pow(a,2);  
7.   
  

Level 2:
1. Create own gene
	Enter three codons (3 nucleotides each)
2. If statement questions
	char dnaToRna(char n)
		if n == 'A' then
			return 'U';
3. For loop. Calculate i by counting number of elements that they've entered plus start and stop codone.
	How many RNA nucleotides are needed to transcribe the DNA nucleotides in your gene?
4. rna[i] = dnaToRna(dna[i]);
	Each RNA nucleotide base corresponds to: 
		Answer: its complementary DNA nucleotide base
5. for i = 0; i < #rna/3; i++
	How many codons does your RNA sequence contain?
		RNA nucleotides divided by 3
6. codons[i] = rna[i*3]+rna[i*3+1]+rna[i*3+2];
	The nth codon corrseponds to n*3