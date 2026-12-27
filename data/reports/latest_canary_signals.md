# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T08:52:33.108417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.0287` n `240`; crypto_major avg `0.012` n `8`; equity avg `-0.017` n `206`; fx avg `0.0076` n `6`; index avg `-0.002` n `27`; metal avg `-0.0016` n `21`; unknown avg `-0.1676` n `1373`
- 1h: commodity avg `0.0228` n `13`; crypto_alt avg `0.2297` n `240`; crypto_major avg `0.2994` n `8`; equity avg `-0.003` n `206`; fx avg `0.0076` n `6`; index avg `0.0001` n `27`; metal avg `0.0035` n `21`; unknown avg `0.1094` n `1311`
- 4h: commodity avg `0.0141` n `13`; crypto_alt avg `0.7723` n `240`; crypto_major avg `0.8271` n `8`; equity avg `0.0997` n `206`; fx avg `0.0279` n `6`; index avg `0.0084` n `27`; metal avg `0.02` n `21`; unknown avg `14.4608` n `1289`
- 24h: commodity avg `-0.0314` n `13`; crypto_alt avg `0.1474` n `240`; crypto_major avg `0.7653` n `8`; equity avg `0.4861` n `203`; fx avg `-0.0193` n `6`; index avg `0.0086` n `27`; metal avg `0.0535` n `21`; unknown avg `155.9661` n `1045`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
