# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T14:52:36.500755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0187` n `13`; crypto_alt avg `-0.066` n `240`; crypto_major avg `0.0622` n `8`; equity avg `0.0045` n `206`; fx avg `0.0` n `6`; index avg `0.0011` n `27`; metal avg `0.001` n `21`; unknown avg `1.3456` n `1369`
- 1h: commodity avg `0.0035` n `13`; crypto_alt avg `0.5064` n `240`; crypto_major avg `0.7628` n `8`; equity avg `0.1484` n `206`; fx avg `-0.0073` n `6`; index avg `0.0143` n `27`; metal avg `0.0081` n `21`; unknown avg `2.1341` n `1345`
- 4h: commodity avg `0.0323` n `13`; crypto_alt avg `-0.0718` n `240`; crypto_major avg `0.2324` n `8`; equity avg `0.1038` n `206`; fx avg `-0.0136` n `6`; index avg `-0.0024` n `27`; metal avg `0.0075` n `21`; unknown avg `2.9228` n `1331`
- 24h: commodity avg `-0.028` n `13`; crypto_alt avg `0.1422` n `240`; crypto_major avg `0.2889` n `8`; equity avg `0.5064` n `203`; fx avg `-0.0354` n `6`; index avg `0.0157` n `27`; metal avg `0.0484` n `21`; unknown avg `3.7743` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
