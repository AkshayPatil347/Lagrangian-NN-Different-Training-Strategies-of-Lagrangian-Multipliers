# Lagrangian-NN-Different-Training-Strategies-of-Lagrangian-Multipliers

Claim -> Lagragian NN performs on par if not better than Feedforward NN , and if the base architecture is changed to CNN or VIT then it will theoretically perform on par if not better as well... owing to activation function being trainable for the given dataaaset for fixed depth architectures.

Following Strategies to train Lagrangian Multipliers are implemented...

LagrangianNNOVRClassifier()
WeightedAverageLagrangianNNOVRClassifier()
GeneralLagrangianNNOVRClassifier()
ChebyshevConstrainedLagrangianNN()
ChebyshevConstrainedNN()
Multilayered Monomial and Chebyshev Basis along with other basis can also be implemented...

Lagrangian NN -> Shared Lagrangian Vectors per class (Implemented Below) ...

Different Number of Classifiers Setup -> Shannon , OVR , OVO , T number, ECOC etc . from my complete SVM Different Multiclass training Strategies -> WW , CS , Lee Lin Wahba etc. -> Yet to be implemented , will be uploaded when implemented...

Other Lagrangian NN Strategies (Remaining) -> Yet to be implemented...will be uploaded when implemented...

Regularization Methods (Different alphas for different datapoints satisfying the nearness regularization constraints)
Analytical Solutions via Lagrangian NN (in Logistic Regression , in FFNN)
Averaging Methods (Different alphas for different datapoints) and averaging the one to many alphas for Inference
Kernel Matrix via chunking to find alphas
Symmetry Included in Lagrangian NN
Dual of FFNN
Other Remaining Training Strategies from my researches if any...
SOTA via Quantum/Classical Linearized NN or Compact Lagrangian NN

References -> Implementation of Best NN is Lagrangian NN with variable width for CIFAR 10 dataset and the claim still holds...

Also majority of researches related to Lagrangian NN are referenced... Refer my research gate profile....
