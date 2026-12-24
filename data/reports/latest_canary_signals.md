# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T18:07:38.730935+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0415` n `13`; crypto_alt avg `-0.3529` n `240`; crypto_major avg `-0.5665` n `8`; equity avg `-0.214` n `198`; fx avg `0.0082` n `6`; index avg `-0.0078` n `27`; metal avg `0.0189` n `21`; unknown avg `4.9648` n `1348`
- 1h: commodity avg `-0.1212` n `13`; crypto_alt avg `-0.4448` n `240`; crypto_major avg `-0.946` n `8`; equity avg `-0.5428` n `198`; fx avg `0.0123` n `6`; index avg `-0.0567` n `27`; metal avg `-0.0287` n `21`; unknown avg `6.6803` n `1344`
- 4h: commodity avg `-0.0857` n `13`; crypto_alt avg `0.4432` n `240`; crypto_major avg `0.5865` n `8`; equity avg `0.2509` n `198`; fx avg `0.0336` n `6`; index avg `0.0012` n `27`; metal avg `-0.0382` n `21`; unknown avg `3.8569` n `1332`
- 24h: commodity avg `-0.5988` n `13`; crypto_alt avg `2.6792` n `240`; crypto_major avg `2.9908` n `8`; equity avg `1.3579` n `197`; fx avg `0.0868` n `6`; index avg `0.0836` n `27`; metal avg `0.4088` n `21`; unknown avg `28.5778` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
