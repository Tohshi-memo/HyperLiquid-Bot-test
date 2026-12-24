# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T04:37:33.203673+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.051` n `13`; crypto_alt avg `-0.1042` n `240`; crypto_major avg `-0.0313` n `8`; equity avg `-0.0118` n `196`; fx avg `-0.0143` n `6`; index avg `-0.0014` n `27`; metal avg `0.0009` n `21`; unknown avg `0.2114` n `1370`
- 1h: commodity avg `-0.0956` n `13`; crypto_alt avg `-0.2565` n `240`; crypto_major avg `0.2781` n `8`; equity avg `0.0983` n `196`; fx avg `-0.0183` n `6`; index avg `0.0016` n `27`; metal avg `0.0382` n `21`; unknown avg `-0.0724` n `1330`
- 4h: commodity avg `-0.1524` n `13`; crypto_alt avg `-0.2278` n `240`; crypto_major avg `0.205` n `8`; equity avg `-0.2234` n `196`; fx avg `0.0641` n `6`; index avg `-0.0393` n `27`; metal avg `0.2453` n `21`; unknown avg `-0.0606` n `1330`
- 24h: commodity avg `-0.7787` n `13`; crypto_alt avg `0.7523` n `240`; crypto_major avg `0.8114` n `8`; equity avg `1.8823` n `196`; fx avg `-0.0003` n `6`; index avg `0.1559` n `27`; metal avg `0.7571` n `21`; unknown avg `3.5337` n `1094`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
