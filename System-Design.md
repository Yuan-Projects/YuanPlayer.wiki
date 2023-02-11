yuanplayer-core diagram

<div style="width: 640px; height: 480px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:640px; height:480px" src="https://lucid.app/documents/embedded/22372613-08e9-48f3-a236-4f0513e778b4" id="6JbwVCrAdBqO"></iframe></div>

![](https://lh3.googleusercontent.com/fife/AMPSemfyE8TyW-qo3FiTZW4MGYv6ym6DndHAe5mcJM0dfCvP77TzZyAbVKfIECgbck06wBLv0HFHWfc0HFOF4fFWgYxT1jXsJGBQ1h2Z3iGDNIlW_3qThzlHJTaznUojHzAVbxiqMy2XC1Kfq9ZiGQp4ZCccwKNiMTCO6gbLsqR5tmiv6ox91Trd0WYGvM8nAIuaSbfLw3JrGwyK5PumgO6AYGbS7NhQ6aNHqvBX6zDTWBeMsBpQc3UFpyEInSIpXcgDoUyp3LmDcZ1Nfglp9rMWB-MTB1RbbjJwveJRTPmiF49oCMtkZDq8ueSxde7D3rqTcGICGwF_PGRydeMwf83enLti1VKb6n15xJyylOpFY0yUfAsxlCxNBRsyiuy9bxhUQQmsskes3zyZ9hZXfrnymBwLr0HxTSP0Blw0bh_2eUQGf02sHyGU2x8ot3-3AML1y4vJmvi1ChO1hRp-2PzN8GH1d4BOCne9oc-65qMJdCngfsJQY1a-cgk8bGkIeUYpQlpna98Xf7H64E52pnSU69qcGN032_B4zq0R7BlIFOJrIbMMcN4fBY4NqwfAisTxFPMrnGne0Jxg5cic8IhG1A5fR70hplps5fBBLZlVZANc9xCWY5QpsZ7tUjfpqJ78SQTkP6uPauNhyokgd_laQB9ffC28Gp6_CI1tWu2YPOG7jpBpZsFoEZ3AuOo9MX9WeRBfdztldxH6IfshLFFAgQ09WE7T0JAqvB3KxmDpQ4JInaLoIbgeiG_LJ4tF7WioG6prJUkZ2v19Yk3I0GqmYukJIMzMm0gNSgzkYtkNU7Jjp9_LoT64Ov-KrSBCyjd4-Sq6yUg9d_lXW4s7TGZRMCqrinP6xzjQzpkilhXxzsm2dhv6uUdRZSwHApy65TZ_cGpr5QxGCfJSnBqmt6zZRYWvf2KN7vhN3YGLSzfZswXz5ulqLR0WSTRCBiStlNNEoRT9UTNc1vbWqHo15ixl2e4Ym0ZHfcD5TMSCprCnzCY-xi3oI3NKigjfcL4cxeIxERckLbujSEBkQ1-EgpdNnL05YsOqb_XOKAdQohALXYDIaYWuYTWNh1VF7NXKAnP3pFjZmEcL1aboRwXLwtUIrxYEr6Pw3jMmo0Jm_oz3Bx8yDxcd0aSx-TOXOMlVaVh1ZLhUpJg9RjHLJ4Dm-CbzIsCBEoEdIMzNaJRCy4Ak-Jmt7vOme-KbOPBTJCzD7hWI7e-TFunVV0NaJZsMhwhIDLPdLjUVgQvhv2gTInTc40BJ6bZQYnJ42h7x8HWVfm0yE9MohUqwEu-TRxHlNvk5DhfOAjO24GUuUSAMwtZREiyoXT6ZoHhjKUuTvx5yP2DTZ7mV7vO5rPKk9__94q6HQwNlKGN-nxLVd7Ix5S5mEV9EGwfmmwV9u4u1ee7DiDD7cgHw_nDA-XjdjV_tB0Rd_19wiAwMaedJ5QFJKVHiZTylOU_TZ_sxRGXsvHpCgVSU6fMms3I4K0LaBfwmBwf09Q=w1920-h892)

## The Playlist

**Features**

- The shuffle playback can be turned on/off.
  - When the repeat mode is 'one', this option has no effect.
  - When it is on
    - Generate a new playlist based on the original one.
    - Point the `index` to `0`.
    - When the next track is to be played, choose the next track in the new playlist.
    - When the previous track is to be played, choose the previous one in the new playlist.
  - When it is off
    - remove the newly generated playlist(if any), and use the original playlist.
    - Point the `index` to `0`.
    - When the next track is to be played, choose the next track in the original playlist.
    - When the previous track is to be played, choose the previous one in the original playlist.
- Repeat mode: ['all', 'one', 'off']
  - When it is 'all', play the track in the playlist in order and repeat the playlist infinitely.
  - When it is 'one', repeat the current track when the playback finishes.
  - When it is 'off', the playback stops at the end of the playlist.
- 

