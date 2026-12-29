Modification of publicly available Anura3D Mohr-Coulomb strain softening external soil model: https://github.com/CriticalSoilModels/MohrCoulomb_StrainSoft. Specifically,
strain softening parameter is defined in accordance with definition of FLAC strain softening constitutive model: https://docs.itascacg.com/flac3d700/common/models/ssoft/doc/modelssoft.html.
In the supplementary files, an Anura3D triaxial test .gid file is included, as are MATLAB and FLAC2D simulation files for the same triaxial test so the outputs can be 
compared.  

Technical notes:
-It was observed that when the softening derivative |dphi/dkappa| (phi is Mohr-Coulomb friction angle, kappa is softening parameter) exceeded some critical level, triaxial test simulation outputs were not physically reasonable in the sense that Kuhn-Tucker conditions were violated.
-The triaxial test Anura3D/MATLAB/FLAC2D simulation routines use a very small number of elements, whereby the imposed axial strain and lateral stress boundary conditions prevent shear banding of the material sample.  For this reason, the axial stress vs axial strain plots shown in MCSS.png describe an unstable homogeneous state of the material during strain softening, which simplifies comparison of the simulation routines.  However, if the number of elements is increased, strain localization with mesh dependent shear band thickness is anticipated to occur in all cases, and direct comparison of simulation outputs requires more careful consideration of the numerical procedures being used.    
