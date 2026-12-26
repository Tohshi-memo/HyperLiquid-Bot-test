# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T07:22:27.677582+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `-0.0467` n `240`; crypto_major avg `0.2145` n `8`; equity avg `-0.004` n `198`; fx avg `-0.0007` n `6`; index avg `-0.0005` n `27`; metal avg `0.0044` n `21`; unknown avg `0.5024` n `1370`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `-0.195` n `240`; crypto_major avg `0.1053` n `8`; equity avg `0.0026` n `198`; fx avg `-0.0018` n `6`; index avg `0.0036` n `27`; metal avg `0.0027` n `21`; unknown avg `-0.11` n `1354`
- 4h: commodity avg `0.0262` n `13`; crypto_alt avg `-0.4337` n `240`; crypto_major avg `-0.5579` n `8`; equity avg `-0.0382` n `198`; fx avg `-0.0102` n `6`; index avg `-0.0099` n `27`; metal avg `0.0007` n `21`; unknown avg `-0.2408` n `1320`
- 24h: commodity avg `0.0529` n `13`; crypto_alt avg `-0.6437` n `240`; crypto_major avg `-1.572` n `8`; equity avg `-0.2616` n `198`; fx avg `0.0042` n `6`; index avg `-0.0246` n `27`; metal avg `0.03` n `21`; unknown avg `231.3901` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
