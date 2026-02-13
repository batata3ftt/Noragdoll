-- LocalScript dentro de StarterPlayerScripts ou Character

local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

-- Desativa ragdoll
if humanoid:FindFirstChild("IsRagdoll") then
    humanoid.IsRagdoll.Value = false
end

-- Caso o jogo use ChangeState para ragdoll
humanoid:GetPropertyChangedSignal("Health"):Connect(function()
    -- mantém o personagem fora de ragdoll
    if humanoid:GetState() == Enum.HumanoidStateType.Ragdoll then
        humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
    end
end)
