# 2026-Multimedia-Programming

Spring 2026\
MARTE Lab, Department of Multimedia, Dongguk University, Seoul\
Lecturer: Gwangyu Lee

## GrandMA3
[GrandMA3 onPC](https://www.malighting.com/downloads/products/grandma3/)    
[Maverick Force 1 Spot](https://chauvetprofessional.com/product/maverick-force-1-spot/#specs)

## References

[2025 Multimedia Programming/10 Lighting in Computer Graphics/TD 1](https://github.com/gwangyu-lee/2025-Multimedia-Programming/tree/main/10%20Lighting%20in%20Computer%20Graphics/TD%201)    
[2025 Multimedia Programming/09-1 Lighting in Computer Graphics](https://github.com/gwangyu-lee/2025-Multimedia-Programming/tree/main/09-1%20Lighting%20in%20Computer%20Graphics/TD)    
[MediaPipe TouchDesigner Plugin](https://github.com/torinmb/mediapipe-touchdesigner)

```
textOp = op('text2')
tableOp = op('table1')

chars = []

if textOp.numRows > 0:
	text = textOp.text

	for c in text:
		if c == ' ':
			chars.append(' ')
		else:
			chars.append(c)
	tableOp.clear()
	tableOp.appendRow(chars)
```
