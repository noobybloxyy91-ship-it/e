-- LocalScript (place in StarterGui)
-- Key system: key = "ZaCooked", copies discord invite on success, then runs executeScript()

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local DISCORD_LINK = "https://discord.gg/fYzezCA3Um"
local CORRECT_KEY = "ZaCooked"

-- Utility: safe clipboard attempt (works in exploit environments / dev console where allowed)
local function tryCopyToClipboard(text)
    local ok, err = pcall(function()
        if setclipboard then
            setclipboard(text)
        end
    end)
    return ok
end

-- What to run after key success
local function executeScript()
    -- <<< REPLACE THE CONTENTS OF THIS FUNCTION WITH YOUR OWN GAME LOGIC >>>
    -- IMPORTANT: Only use legitimate game code here (unlock UI, enable features, award in-game items using
    -- proper RemoteEvent/RemoteFunction calls to your game server, etc.). Do NOT call or attempt to use
    -- exploit-specific remote calls that bypass server-side checks.

    -- Example safe placeholder:
    warn("Key accepted — executeScript() called. Replace this with your allowed code.")
    -- Example: enable a demo UI
    -- local myFeature = player:FindFirstChild("PlayerGui"):FindFirstChild("MyFeatureGui")
    -- if myFeature then myFeature.Enabled = true end

    -- END OF USER REPLACEABLE CODE
end

-- Build GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "KeySystemGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.new(0, 460, 0, 220)
main.Position = UDim2.new(0.5, 0, 0.5, 0)
main.AnchorPoint = Vector2.new(0.5, 0.5)
main.BackgroundColor3 = Color3.fromRGB(26, 153, 68) -- green
main.BorderSizePixel = 0
main.Parent = screenGui

local mainCorner = Instance.new("UICorner", main)
mainCorner.CornerRadius = UDim.new(0, 16)

local stroke = Instance.new("UIStroke", main)
stroke.Thickness = 2
stroke.Transparency = 0.2

local title = Instance.new("TextLabel")
title.Name = "Title"
title.Parent = main
title.Size = UDim2.new(1, -32, 0, 44)
title.Position = UDim2.new(0, 16, 0, 12)
title.BackgroundTransparency = 1
title.Text = "Enter Key"
title.Font = Enum.Font.GothamBold
title.TextSize = 26
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextColor3 = Color3.fromRGB(255,255,255)

local info = Instance.new("TextLabel")
info.Name = "Info"
info.Parent = main
info.Size = UDim2.new(1, -32, 0, 40)
info.Position = UDim2.new(0, 16, 0, 66)
info.BackgroundTransparency = 1
info.Font = Enum.Font.Gotham
info.TextSize = 15
info.TextWrapped = true
info.TextXAlignment = Enum.TextXAlignment.Left
info.TextColor3 = Color3.fromRGB(240,240,240)
info.Text = "join discord for key " .. DISCORD_LINK

local inputBox = Instance.new("TextBox")
inputBox.Name = "KeyBox"
inputBox.Parent = main
inputBox.Size = UDim2.new(1, -32, 0, 48)
inputBox.Position = UDim2.new(0, 16, 0, 114)
inputBox.PlaceholderText = "Enter key here"
inputBox.ClearTextOnFocus = false
inputBox.Font = Enum.Font.Gotham
inputBox.TextSize = 20
inputBox.Text = ""
inputBox.BackgroundColor3 = Color3.fromRGB(255,255,255)
inputBox.TextColor3 = Color3.fromRGB(25,25,25)
local inputCorner = Instance.new("UICorner", inputBox)
inputCorner.CornerRadius = UDim.new(0, 10)

local validateBtn = Instance.new("TextButton")
validateBtn.Name = "Validate"
validateBtn.Parent = main
validateBtn.Size = UDim2.new(0, 120, 0, 40)
validateBtn.Position = UDim2.new(1, -140, 1, -56)
validateBtn.Font = Enum.Font.GothamSemibold
validateBtn.TextSize = 18
validateBtn.Text = "Validate"
validateBtn.TextColor3 = Color3.fromRGB(255,255,255)
validateBtn.BackgroundColor3 = Color3.fromRGB(18, 115, 47)
local validateCorner = Instance.new("UICorner", validateBtn)
validateCorner.CornerRadius = UDim.new(0, 10)

local copyBtn = Instance.new("TextButton")
copyBtn.Name = "CopyInvite"
copyBtn.Parent = main
copyBtn.Size = UDim2.new(0, 160, 0, 34)
copyBtn.Position = UDim2.new(0, 16, 1, -50)
copyBtn.Font = Enum.Font.Gotham
copyBtn.TextSize = 14
copyBtn.Text = "Copy Discord Link"
copyBtn.TextColor3 = Color3.fromRGB(255,255,255)
copyBtn.BackgroundColor3 = Color3.fromRGB(22,120,50)
local copyCorner = Instance.new("UICorner", copyBtn)
copyCorner.CornerRadius = UDim.new(0, 8)

local feedback = Instance.new("TextLabel")
feedback.Name = "Feedback"
feedback.Parent = main
feedback.Size = UDim2.new(1, -200, 0, 20)
feedback.Position = UDim2.new(0, 16, 1, -86)
feedback.BackgroundTransparency = 1
feedback.Font = Enum.Font.Gotham
feedback.TextSize = 14
feedback.TextXAlignment = Enum.TextXAlignment.Left
feedback.TextColor3 = Color3.fromRGB(245,245,245)
feedback.Text = ""

-- Simple appear tween
main.Position = UDim2.new(0.5, 0, -0.5, 0)
TweenService:Create(main, TweenInfo.new(0.6, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)}):Play()

-- Validation logic
local function setFeedback(text, color)
    feedback.Text = text or ""
    if color then
        feedback.TextColor3 = color
    end
end

local function successFlow()
    setFeedback("Key accepted — copying Discord link to clipboard (if supported)...", Color3.fromRGB(200,255,200))
    local copied = tryCopyToClipboard(DISCORD_LINK)
    if copied then
        setFeedback("Key accepted — Discord link copied to clipboard.", Color3.fromRGB(200,255,200))
    else
        setFeedback("Key accepted — clipboard not available in this environment.", Color3.fromRGB(200,255,200))
    end

    -- Play a success tween and then run the user's script
    local fadeTween = TweenService:Create(main, TweenInfo.new(0.4), {BackgroundTransparency = 1, Position = UDim2.new(0.5, 0, -0.5, 0)})
    fadeTween:Play()
    fadeTween.Completed:Connect(function()
        -- Destroy UI then run executeScript
        screenGui:Destroy()
        -- Run inside pcall to avoid runtime errors breaking client
        local ok, err = pcall(executeScript)
        if not ok then
            warn("executeScript error:", err)
        end
    end)
end

local function failFlow()
    setFeedback("Incorrect key. Please join the Discord to get the key.", Color3.fromRGB(255,170,170))
    -- brief shake animation
    local orig = main.Position
    local t1 = TweenService:Create(main, TweenInfo.new(0.04), {Position = UDim2.new(orig.X.Scale, orig.X.Offset - 8, orig.Y.Scale, orig.Y.Offset)})
    local t2 = TweenService:Create(main, TweenInfo.new(0.04), {Position = UDim2.new(orig.X.Scale, orig.X.Offset + 8, orig.Y.Scale, orig.Y.Offset)})
    local t3 = TweenService:Create(main, TweenInfo.new(0.04), {Position = orig})
    t1:Play(); t1.Completed:Wait()
    t2:Play(); t2.Completed:Wait()
    t3:Play()
end

local function validateKey()
    local entered = tostring(inputBox.Text or "")
    if entered == CORRECT_KEY then
        successFlow()
    else
        failFlow()
    end
end

validateBtn.MouseButton1Click:Connect(validateKey)
inputBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        validateKey()
    end
end)

copyBtn.MouseButton1Click:Connect(function()
    local ok = tryCopyToClipboard(DISCORD_LINK)
    if ok then
        setFeedback("Discord link copied to clipboard.", Color3.fromRGB(200,255,200))
    else
        setFeedback("Clipboard not available in this environment.", Color3.fromRGB(255,230,120))
    end
end)
