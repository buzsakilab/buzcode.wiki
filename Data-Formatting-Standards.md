# EVENTS
File naming format: fbasename.eventName.event.mat

Example Struct fields:
*           times: neuroscope compatible matrix with 1-3 columns [timestamps], [starts stops], or [starts peaks stops]
*      amplitudes: [Nx1 matrix]


# RECORDING DATA
File naming format: fbasename.xml

[LoadParameters.m](https://github.com/buzsakilab/buzcode/blob/master/externalPackages/FMAToolbox/IO/LoadParameters.m)

Example Struct fields:
*           session: [1×1 struct]
*       spikeGroups: [1×1 struct]
*         nChannels: 128
*             nBits: 16
*             rates: [1×1 struct]
*          FileName: 'DT2_rPPC_rCCG_3540um_1288um_20160227_160227_121226'
*        SampleTime: 50
*          nElecGps: 13
*            ElecGp: {1×13 cell}
*        HiPassFreq: 500
*              Date: '2016-02-27'
*      VoltageRange: 20
*     Amplification: 1000
*            Offset: 0
*     lfpSampleRate: 1250
*          AnatGrps: {1×13 cell}
*           SpkGrps: {1×13 cell}``