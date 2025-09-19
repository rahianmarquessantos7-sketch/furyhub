local brainhotName = "Brainhot" -- nome da Tool

-- Função que deixa personagem invisível ou visível
local function setInvisivel(char, estado)
	if not char then return end
	
	for _, parte in pairs(char:GetDescendants()) do
		if parte:IsA("BasePart") or parte:IsA("Decal") then
			if estado then
				parte.Transparency = 1
				if parte:IsA("BasePart") then
					parte.CanCollide = false -- não colide
				end
			else
				parte.Transparency = 0
				if parte:IsA("BasePart") then
					parte.CanCollide = true
				end
			end
		end
	end
end

-- Detectar quando um player entra no jogo
game.Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function(char)
		char.ChildAdded:Connect(function(tool)
			if tool:IsA("Tool") and tool.Name == brainhotName then
				tool.Equipped:Connect(function()
					setInvisivel(char, true) -- fica invisível
					for _, parte in pairs(tool:GetDescendants()) do
						if parte:IsA("BasePart") or parte:IsA("Decal") then
							parte.Transparency = 1
						end
					end
				end)

				tool.Unequipped:Connect(function()
					setInvisivel(char, false) -- volta visível
					for _, parte in pairs(tool:GetDescendants()) do
						if parte:IsA("BasePart") or parte:IsA("Decal") then
							parte.Transparency = 0
						end
					end
				end)
			end
		end)
	end)
end)
