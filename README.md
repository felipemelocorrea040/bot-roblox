local TextChatService = game:GetService("TextChatService")
local Players = game:GetService("Players")
local SoundService = game:GetService("SoundService")

local GeneralChannel = TextChatService.TextChannels.RBXGeneral
local BOT = "[BOT]"

-- Criar som global
local music = Instance.new("Sound")
music.Name = "MusicBot"
music.Looped = true
music.Volume = 1
music.Parent = SoundService

-- função pra falar globalmente
local function say(text)
	GeneralChannel:SendAsync(BOT .. " " .. text)
end

say("BOT carregado para TODOS os jogadores!")

GeneralChannel.MessageReceived:Connect(function(message)
	local jogador = Players:GetPlayerByUserId(message.TextSource.UserId)
	if not jogador then return end

	local text = message.Text:lower()

	----------
	-- Comandos
	----------

	if text == "!oi" then
		say("Olá, " .. jogador.Name .. "!")
	end

	if text == "!help" then
		say("Comandos: !oi, !help, !hora, !data, !music <id>, !stopmusic")
	end

	if text == "!hora" then
		say("Hora atual: " .. os.date("%H:%M:%S"))
	end

	if text == "!data" then
		say("Data de hoje: " .. os.date("%d/%m/%Y"))
	end

	-- Música global
	if text:sub(1,7) == "!music" then
		local id = text:sub(9)

		if id == "" then
			say("Use: !music <ID>")
			return
		end

		music.SoundId = "rbxassetid://" .. id
		music:Play()
		say("Tocando música para TODOS! (ID: " .. id .. ")")
	end

	if text == "!stopmusic" then
		music:Stop()
		say("Música parada.")
	end
	
end)
