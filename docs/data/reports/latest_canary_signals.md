# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T19:22:26.956066+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `-0.0048` n `240`; crypto_major avg `-0.1092` n `8`; equity avg `-0.0187` n `198`; fx avg `0.0` n `6`; index avg `-0.0001` n `27`; metal avg `-0.003` n `21`; unknown avg `1.244` n `1374`
- 1h: commodity avg `0.0335` n `13`; crypto_alt avg `0.0271` n `240`; crypto_major avg `-0.1313` n `8`; equity avg `-0.021` n `198`; fx avg `-0.0027` n `6`; index avg `0.0006` n `27`; metal avg `0.0036` n `21`; unknown avg `0.5332` n `1354`
- 4h: commodity avg `-0.0679` n `13`; crypto_alt avg `0.1675` n `240`; crypto_major avg `0.1925` n `8`; equity avg `0.0899` n `198`; fx avg `0.0053` n `6`; index avg `0.0095` n `27`; metal avg `0.0297` n `21`; unknown avg `8.3419` n `1344`
- 24h: commodity avg `0.0419` n `13`; crypto_alt avg `0.4927` n `240`; crypto_major avg `1.27` n `8`; equity avg `-0.1048` n `198`; fx avg `-0.0459` n `6`; index avg `-0.0484` n `27`; metal avg `0.0892` n `21`; unknown avg `3.1856` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
