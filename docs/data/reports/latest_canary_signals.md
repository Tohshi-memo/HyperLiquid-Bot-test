# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T08:52:38.222395+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0296` n `13`; crypto_alt avg `-0.0095` n `239`; crypto_major avg `0.0968` n `8`; equity avg `-0.0402` n `168`; fx avg `0.0077` n `6`; index avg `0.001` n `27`; metal avg `0.0298` n `21`; unknown avg `0.083` n `1265`
- 1h: commodity avg `0.0698` n `13`; crypto_alt avg `-0.1237` n `239`; crypto_major avg `0.1325` n `8`; equity avg `0.098` n `168`; fx avg `0.0397` n `6`; index avg `0.0109` n `27`; metal avg `0.037` n `21`; unknown avg `5.8446` n `1241`
- 4h: commodity avg `0.1326` n `13`; crypto_alt avg `-0.3062` n `239`; crypto_major avg `-0.127` n `8`; equity avg `-0.4561` n `168`; fx avg `0.1072` n `6`; index avg `-0.0481` n `27`; metal avg `0.1559` n `21`; unknown avg `1.8234` n `1223`
- 24h: commodity avg `-0.0655` n `13`; crypto_alt avg `2.3206` n `239`; crypto_major avg `2.1393` n `8`; equity avg `1.3532` n `168`; fx avg `-0.0051` n `6`; index avg `0.1083` n `27`; metal avg `-0.0263` n `21`; unknown avg `47.9881` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0481`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0411`, n `668`, weak_sample_signal
