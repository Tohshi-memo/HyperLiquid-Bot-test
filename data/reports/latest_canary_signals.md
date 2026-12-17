# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T18:22:28.720417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2756` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0542` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.042` n `13`; crypto_alt avg `0.1122` n `240`; crypto_major avg `-0.029` n `8`; equity avg `0.0305` n `170`; fx avg `-0.006` n `6`; index avg `0.0039` n `27`; metal avg `0.0085` n `21`; unknown avg `0.0178` n `1281`
- 1h: commodity avg `-0.1283` n `13`; crypto_alt avg `0.0101` n `240`; crypto_major avg `-0.1728` n `8`; equity avg `0.2244` n `170`; fx avg `-0.0118` n `6`; index avg `0.0483` n `27`; metal avg `0.1347` n `21`; unknown avg `0.2376` n `1256`
- 4h: commodity avg `0.019` n `13`; crypto_alt avg `2.2434` n `240`; crypto_major avg `2.2946` n `8`; equity avg `2.3195` n `170`; fx avg `0.0442` n `6`; index avg `0.3114` n `27`; metal avg `0.2404` n `21`; unknown avg `-0.1535` n `1240`
- 24h: commodity avg `0.3044` n `13`; crypto_alt avg `7.2394` n `240`; crypto_major avg `7.8359` n `8`; equity avg `6.9749` n `170`; fx avg `-0.1414` n `6`; index avg `0.6514` n `27`; metal avg `1.1972` n `21`; unknown avg `9.8042` n `1094`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1962`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1879`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1793`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
