# Lagrangian-NN-Different-Training-Strategies-of-Lagrangian-Multipliers

Claim -> Lagragian NN performs on par if not better than Feedforward NN , and if the base architecture is changed to CNN or VIT then it will theoretically perform on par if not better as well... owing to activation function being trainable for the given dataaaset for fixed depth architectures.

Following Strategies to train Lagrangian Multipliers are implemented...and the Results of Implementation ->

LagrangianNNOVRClassifier -> Epoch: 47 / 500 Train Loss :0.00907524 Train Accuracy : 0.6909 Val Accuracy : 0.5042

WeightedAverageLagrangianNNOVRClassifier() -> Epoch: 70 / 500 Train Loss :0.00099706 Train Accuracy : 0.6544 Val Accuracy : 0.5212 # Max Val Accuracy -> 0.54

GeneralLagrangianNNOVRClassifier() -> Epoch: 146 / 500 Train Loss :0.01048442 Train Accuracy : 0.6354 Val Accuracy : 0.4508 # Max Val Accuracy 0.46

ChebyshevConstrainedLagrangianNN() -> Epoch: 84 / 500 Train Loss :0.00120571 Train Accuracy : 0.6512 Val Accuracy : 0.4305

ChebyshevConstrainedNN() (1e-5 as LR) -> Epoch: 68 / 500 Train Loss :0.00200014 Train Accuracy : 0.5045 Val Accuracy : 0.3650 , Later overfits

MMSPA with Monomial and Chebyshev Basis can also be implemented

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
