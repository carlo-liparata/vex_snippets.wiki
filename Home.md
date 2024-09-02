
# Deform crowd agent by rig

https://github.com/user-attachments/assets/99c30e77-e360-49c6-97c7-fb14e0ae438a

Deform randomly each agent following a deformed rig.

The @scaleinheritance attribute changes how the scale on the point works. Here is the page from the docs that gives more explanations:
https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--computetransform.html
```
//set @scaleinheritance
@scaleinheritance = chi("scale");
```
Move the @localtransform attribute data from points to an array detail attribute.
Put the following code in a detail wrangle on both the rig and the deformed rig stream:
```
int maxpt = @numpt;
matrix localtransforms[];

for (int i=0; i<maxpt; i++) {
    matrix transform = point(0,"localtransform", i);
    append(localtransforms, transform);
}

4[]@localtransformArray = localtransforms;
```
This block of code does the actual deformations. In the first input connect the crowd agents, the second input is the agent's rig, the third input is the deformed rig.
```
//input0 is crowd
//input1 is baseRig+computetransform
//input2 is deformedRig+computetransform
//watch out for @scaleinheritance on deformed rig

float randomAttr = fit01(rand(@ptnum),ch("min_deform"),ch("max_deform"));
//float randomAttr = ch("test_blend"); //use this to test or debug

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
```
The setup looks like this, the computetransform nodes are there just to create the @localtransform attribute.
![immagine](https://github.com/carlo-liparata/vex_snippets/assets/122491556/c3a4c67c-a2aa-473a-a5e6-ff9bfe75e4fe)

# Bend a line with a parabola shape
It is assumed that the line is perpendicular to the Y axis.
This is the formula I used:
$f(x)=b1(x−a2)(x−a3)(a1−a2)(a1−a3)+b2(x−a1)(x−a3)(a2−a1)(a2−a3)+b3(x−a1)(x−a2)(a3−a1)(a3−a2)$

The first input curve is the the one that is going to be bent. The second one is the one that is used as the lower bound.
```
vector a = point(0,"P",0);
vector b = point(0,"P",(@numpt/2)-1);
vector2 c = set(vector(detail(1,"Pavg"))[0], vector(detail(1,"Pmax"))[1]);
c += chu("c"); //this offset the lower bound of the curve

float p1 = a[1] * ( ((@P.x-b[0])*(@P.x-c[0])) / ((a[0]-b[0])*(a[0]-c[0])) );
float p2 = b[1] * ( ((@P.x-a[0])*(@P.x-c[0])) / ((b[0]-a[0])*(b[0]-c[0])) );
float p3 = c[1] * ( ((@P.x-a[0])*(@P.x-b[0])) / ((c[0]-a[0])*(c[0]-b[0])) );

@P.y = p1+p2+p3;
```
![immagine](https://github.com/carlo-liparata/vex_snippets/assets/122491556/f2344e21-ec1b-41ec-9672-2222361d3c30)
