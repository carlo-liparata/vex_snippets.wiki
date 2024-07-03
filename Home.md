
# Deform crowd agent randomly by rig

`//input0 is crowd
//input1 is baseRig+computetransform
//input2 is deformedRig+computetransform
//watch out for @scaleinheritance on deformed rig

float randomAttr = fit01(rand(@ptnum),ch("min_deform"),ch("max_deform"));
//float randomAttr = ch("test_blend");

matrix anim[] = agentlocaltransforms(0, @primnum);

int animLen = len(anim);

matrix baserig[] = detail(1,"localtransformArray"); 
matrix staticDeformedRig[] = detail(2,"localtransformArray");

matrix transformDifference[];
matrix animatedDeformed[];
matrix animBlend[];


for(int i=0; i<animLen;i++){
    append(transformDifference, anim[i]-baserig[i]);
}

for(int i=0;i<animLen;i++){
    append(animatedDeformed, staticDeformedRig[i]+transformDifference[i]);
}

for (int i=0; i<animLen; i++){
    matrix baseDeformationBlend = slerp(anim[i], animatedDeformed[i], randomAttr);
    append(animBlend, baseDeformationBlend);    
}


setagentlocaltransforms(0, @primnum, animBlend);
`