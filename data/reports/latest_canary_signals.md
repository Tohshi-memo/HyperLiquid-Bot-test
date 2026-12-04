# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T12:37:25.120417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0131` n `13`; crypto_alt avg `0.2253` n `240`; crypto_major avg `0.1094` n `8`; equity avg `-0.0125` n `169`; fx avg `-0.003` n `6`; index avg `0.0024` n `27`; metal avg `0.0212` n `21`; unknown avg `0.4274` n `1265`
- 1h: commodity avg `-0.2049` n `13`; crypto_alt avg `1.0965` n `240`; crypto_major avg `1.0206` n `8`; equity avg `0.1796` n `169`; fx avg `-0.0059` n `6`; index avg `0.0247` n `27`; metal avg `0.0047` n `21`; unknown avg `0.2259` n `1233`
- 4h: commodity avg `-0.3486` n `13`; crypto_alt avg `0.9743` n `240`; crypto_major avg `0.9598` n `8`; equity avg `0.791` n `169`; fx avg `-0.0464` n `6`; index avg `0.0872` n `27`; metal avg `0.0766` n `21`; unknown avg `0.4012` n `1203`
- 24h: commodity avg `-0.7723` n `13`; crypto_alt avg `1.7925` n `240`; crypto_major avg `2.9423` n `8`; equity avg `0.6011` n `169`; fx avg `-0.0345` n `6`; index avg `-0.0554` n `27`; metal avg `-0.7885` n `21`; unknown avg `154.5811` n `1094`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
