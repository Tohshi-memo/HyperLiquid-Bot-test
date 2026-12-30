# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T17:52:38.076903+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0245` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0319` n `13`; crypto_alt avg `-0.2314` n `240`; crypto_major avg `-0.4934` n `8`; equity avg `-0.3327` n `206`; fx avg `0.007` n `6`; index avg `-0.0369` n `27`; metal avg `-0.0298` n `21`; unknown avg `1.8098` n `1507`
- 1h: commodity avg `0.0833` n `13`; crypto_alt avg `-0.2694` n `240`; crypto_major avg `-0.618` n `8`; equity avg `-0.3716` n `206`; fx avg `0.0013` n `6`; index avg `-0.0337` n `27`; metal avg `-0.0644` n `21`; unknown avg `0.4374` n `1481`
- 4h: commodity avg `-0.0945` n `13`; crypto_alt avg `-0.896` n `240`; crypto_major avg `-1.2035` n `8`; equity avg `-1.5574` n `206`; fx avg `0.0011` n `6`; index avg `-0.179` n `27`; metal avg `-0.2525` n `21`; unknown avg `127.0449` n `1448`
- 24h: commodity avg `-0.7808` n `13`; crypto_alt avg `1.415` n `240`; crypto_major avg `-0.0737` n `8`; equity avg `-1.4317` n `206`; fx avg `-0.0689` n `6`; index avg `-0.1399` n `27`; metal avg `-0.3763` n `21`; unknown avg `1.703` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1761`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
