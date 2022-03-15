.text
init:
      	addi x8, zero, 0x0ff    #

loop:
	add x8, x8, x8		# 
	j loop			#

overflow:
        j exit			#     

exit:
	ebreak			#